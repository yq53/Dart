# 视觉采集、检测、多目标跟踪与输出链路详解

> 返回：[端到端数据流总览](./DataFlowOverview.md) ｜ [旧项目拆解导航](./README.md) ｜ 相关专题：[多线程与并发依赖](./ConcurrencyAndThreading.md) ｜ [上下位机串口接口协议](./SerialInterfaceProtocol.md)
>
> **路径约定**：未加前缀的路径均相对于 `dart_vision_jia/`。

本文按数据流经顺序，逐阶段拆解图像从海康相机进入程序，经过色彩转换、HSV 绿灯检测、6 维 EKF 多目标跟踪、目标选择与归一化，直到进入串口打包与旁路录像/GUI 之前的完整数据变换过程。

---

## 一、阶段 1：海康相机采集与像素转换

### 1.1 数据转换明细

- **执行位置**：`cam_thread` 线程的 `camera_thread_fn()`（`src/main.cpp:132-142`）→ `HikCamera::read()`（`src/hik.hpp:84-107`）。
- **相机初始化参数**（`src/hik.hpp:24-52, 168-240`、`config.yaml:1-5`）：
  - 启动时 `camera.init()` 按序列号 `target_sn = "DA1094115"` 在 `MV_USB_DEVICE` 列表中轮询匹配，打开设备后下发 `AcquisitionFrameRate = 200`、`ExposureTime = 1500`（μs）、`Gain = 16.9`（dB）并开启 `AcquisitionFrameRateEnable = true`。
  - **注意**：源码未通过 SDK 设置图像宽高（ROI/Width/Height）与像素格式，因此分辨率和原始像素格式完全取决于相机自身掉电保存的 UserSet 配置（**【待确认问题】**）。

```cpp
// src/hik.hpp:87-96 核心取图与转换逻辑
int n_ret = MV_CC_GetImageBuffer(camera_handle_, &out_frame, 1000);
if (n_ret == MV_OK) {
    const auto current_time = std::chrono::steady_clock::now(); // 未使用
    const auto& info = out_frame.stFrameInfo;
    src = cv::Mat(cv::Size(info.nWidth, info.nHeight), CV_8U, out_frame.pBufAddr);
    const auto pixel_type = info.enPixelType;
    const auto& ref_cvt = CVT_MAP_RGB;
    int cvt_code = ref_cvt.at(pixel_type);
    cv::cvtColor(src, src, cvt_code);
    MV_CC_FreeImageBuffer(camera_handle_, &out_frame);
}
```

| 项 | 具体内容 |
|---|---|
| **输入来源与结构** | 海康 MVS SDK 结构体 `MV_FRAME_OUT out_frame`：含原始字节指针 `pBufAddr` 及帧信息 `stFrameInfo.{nWidth, nHeight, enPixelType}`（阻塞等待最长 1000 ms） |
| **处理与变换** | ① 用 `pBufAddr` 构造零拷贝 `cv::Mat`（`CV_8U`）；② 按 `CVT_MAP_RGB`（`src/hik.hpp:76-83`，支持 4 种 Bayer8、`RGB8_Packed`、`Mono8`）执行 `cv::cvtColor(src, src, cvt_code)` 转成 `CV_8UC3` BGR（`cvtColor` 在通道数变化时会新分配 OpenCV 内存）；③ 调 `MV_CC_FreeImageBuffer` 归还 SDK 缓冲；④ `camera_thread_fn` 中跳过空图，执行 `pkt.frame = src.clone()`（**额外深拷贝一次**）并打上 `std::chrono::steady_clock::now()` 软件时间戳 |
| **输出结构** | `FramePacket`（`src/main.cpp:51-54`）：`cv::Mat frame`（`CV_8UC3` BGR）+ `std::chrono::steady_clock::time_point timestamp` |
| **下游消费者** | `frame_q.push(std::move(pkt))` → `det_thread` |

### 1.2 失败恢复路径

当 `MV_CC_GetImageBuffer` 返回非 `MV_OK` 时，`HikCamera::read()` 同步调用 `restart()`（`src/hik.hpp:97-100, 150-167`）：停止抓图 → 关闭/销毁句柄 → `sleep(1000ms)` → 重新 `load(config_)`（若相机掉线会阻塞在枚举循环）→ `MV_CC_StartGrabbing`，本次 `read()` 返回空 `cv::Mat`，被 `camera_thread_fn` 的 `if (src.empty()) continue;` 忽略。

### 1.3 已确认的相机采集异常与遗留代码

1. **`RGB8_Packed` 断言风险**（`src/hik.hpp:81, 91, 95`）：第 91 行固定按单通道 `CV_8U` 包装 `pBufAddr`，若相机输出 3 通道 `RGB8_Packed`，`COLOR_RGB2BGR` 会触发 OpenCV 通道数断言失败。
2. **`MV_CC_DestroyHandle` 传参不一致**（`src/hik.hpp:146, 154` vs `174, 230`）：`stop()`/`restart()` 误传 `&camera_handle_`（`void**`），而 `initialize_camera()` 传 `camera_handle_`（`void*`）。
3. **未捕获格式异常**：输出不在 `CVT_MAP_RGB` 6 种格式内时 `at()` 抛 `std::out_of_range`，`cam_thread` 未捕获。
4. **遗留代码**：`start()` 第 59 行注释了 `daemon_thread_`，`run_loop()`、`hik_capture_loop()`、`frames_`、`frames_mutex_` 与第 89 行 `current_time` 均未运行。

---

## 二、阶段 2：图像预处理与绿灯候选提取

### 2.1 数据转换明细

- **执行位置**：`det_thread` 的 `detect_thread_fn()`（`src/main.cpp:144-161`）→ `Detect::detect()`（`src/detect.hpp:232-275`）→ `Detect::preprocess()`（`src/detect.hpp:183-215`）。
- **步骤 1 — 预处理 `Detect::preprocess(const cv::Mat& frame)`**：
  1. `cv::cvtColor(frame, hsv, cv::COLOR_BGR2HSV)`：将 BGR 转为 OpenCV HSV 空间（$H \in [0, 179],\; S \in [0, 255],\; V \in [0, 255]$）。
  2. `cv::inRange(hsv, lower_green, upper_green, mask)`：按全局阈值 `lowH..highV`（由 `config.yaml:16-17` 初始化为 `[26, 57, 179]` 至 `[88, 255, 255]`）生成单通道二值掩码 `CV_8UC1`（像素值 `0` 或 `255`）。
  3. `if (enable_roi_) applyROI(mask, frame.size())`：按比例矩形构造缓存掩码 `roi_mask_` 并与 `mask` 做按位与。**但当前仓库 `config.yaml:23` 误写为 `·  roi:`（行首含 `U+00B7`），导致 `config["roi"]` 始终为空，`enable_roi_` 恒为 `false`，该步实际不会执行**。
  4. **未启用旧路径**：`src/detect.hpp:52-150` 的 `neon_diff_threshold_bgr()` 及 `186-202` 行 `G - max(R, B) > D_threshold_` 逻辑已全部注释，对应 `config.yaml:18` 的 `D_threshold: 30` 无代码读取。

- **步骤 2 — 轮廓提取与筛选 `Detect::detect(cv::Mat& frame)`**：
  1. `cv::findContours(mask, contours, cv::RETR_EXTERNAL, cv::CHAIN_APPROX_SIMPLE)` 提取所有外轮廓。
  2. 遍历每个轮廓 `c`，依次计算与过滤（`src/detect.hpp:239-269`）：
     - **图像矩与面积**：`m = cv::moments(c)`，`area = m.m00`；过滤掉 `area < min_area_`（`config.yaml:20` 为 `10`）。**异常**：`max_area_` 虽已从 `config.yaml:21` 读入成员变量，但在循环中**从未检查**。
     - **外接矩形与近方形长宽比过滤**：`box = cv::boundingRect(c)`，`ratio = width / height`；过滤掉 `ratio < 1 - one_one_diff_` 或 `ratio > 1 + one_one_diff_`（`config.yaml:22` 为 `0.4`，保留长宽比在 `[0.6, 1.4]` 之间的轮廓）。
     - **质心计算**：`center = (m.m10 / m.m00, m.m01 / m.m00)`（像素坐标，左上角为原点，+x 向右，+y 向下）。
     - **构造候选对象**：

```cpp
// src/type.hpp:4-12 与 src/detect.hpp:260-268
lights.emplace_back(GreenLight {
    .score = area,                                       // 轮廓零阶矩面积 (px²)
    .bbox = cv::Rect2f(box.x, box.y, box.width, box.height),
    .center = center,                                    // 轮廓质心 (px)
    // 注意：GreenLight::radius 未赋值（默认0），全仓从未读取
});
cv::rectangle(frame, rect, cv::Scalar(255, 0, 0), 2);    // 原地画蓝框（无头模式也会执行）
cv::circle(frame, center, 3, cv::Scalar(0, 255, 0), -1); // 原地画绿点
```

- **步骤 3 — 封装 `ResultPacket`**（`src/main.cpp:154-159`）：
  - `res.lights`：`std::vector<GreenLight>`（本帧全部通过过滤的候选灯，**未排序**）。
  - `res.annotated_frame`：`pkt.frame`（浅拷贝头指针，图像上已经画好所有候选蓝框绿点）。
  - `res.mask`：`detect.getMask()`（仅当 `enable_gui_ == true` 时在 `detect.hpp:271-272` 克隆 `last_mask_`，无头模式下为空 `cv::Mat`）。
  - `res.timestamp`：原样透传 `pkt.timestamp`（来自相机取图时刻）。
  - 通过 `result_q.push(std::move(res))` 交给主线程（容量 `1`，满则丢旧帧）。

---

## 三、阶段 3：多目标卡尔曼跟踪与轨迹生命周期

主线程在正常分支调用 `tracker.update(res.lights, dt, w)`（`src/main.cpp:335`），在 10 ms 超时分支调用 `tracker.update({}, dt, 0)`（`src/main.cpp:291`）。注意第 3 参数 `frame_width` 在 `tracker.hpp:116` 中被注释忽略，未参与任何计算。

### 3.1 每条轨迹内部维护的状态（`Track` 与 6D EKF）

`KalmanTracker` 内部维护 `std::vector<Track> tracks_`（`src/tracker.hpp:56-65, 513`），每条 `Track` 包含：
- **标识与状态机**：`id`（单调递增）、`state`（`TENTATIVE=0` / `CONFIRMED=1` / `LOST=2`）、`hits`（连续命中帧数）、`misses`（连续丢失帧数）、`age`（存活总帧数）、`history`（最多保存 50 个历史后验中心点 `cv::Point2f`）。
- **滤波器 `ExtendedKalmanFilter<6, 4, Predict, Measure>`**（`src/tracker.hpp:15-44`，实现见 `3rdparty/KalmanHyLib/extended_kalman_filter.hpp`）：
  - **6 维状态向量**：$\mathbf{x} = [c_x,\; c_y,\; v_x,\; v_y,\; w,\; h]^T$（中心像素位置、像素速度 px/s、外接框像素宽高）。
  - **4 维观测向量**：$\mathbf{z} = [c_x,\; c_y,\; w,\; h]^T$（直接取自 `GreenLight.center` 与 `GreenLight.bbox.{width, height}`）。
  - **状态转移 `Predict`**（`src/tracker.hpp:17-28`）：匀速模型 $c_x' = c_x + v_x \Delta t,\; c_y' = c_y + v_y \Delta t$，其余 4 维保持不变（本质是线性模型，但在 EKF 框架内仍通过 `ceres::Jet` 自动微分求雅可比 $\mathbf{F}$ 与 $\mathbf{H}$）。
  - **噪声矩阵**：
    - 过程噪声 $\mathbf{Q}(\Delta t)$（`src/tracker.hpp:346-359`）：位置-速度块按白噪声加速度离散化（$\frac{q_v \Delta t^3}{3}$、$\frac{q_v \Delta t^2}{2}$、$q_v \Delta t$），尺寸对角项为 $\frac{q_{\text{size}} \Delta t^3}{3}$。
    - 观测噪声 $\mathbf{R} = \mathrm{diag}(r_{\text{pos}}, r_{\text{pos}}, r_{\text{size}}, r_{\text{size}})$（`src/tracker.hpp:466-473`）。
    - 初始协方差 $\mathbf{P}_0 = \mathrm{diag}(r_{\text{pos}}, r_{\text{pos}}, v_{\max}^2, v_{\max}^2, r_{\text{size}}, r_{\text{size}})$，其中 $v_{\max} = 200$ px/s（`src/tracker.hpp:365-371`）。
  - **缓存状态 `x_pred`**：先由 `predictAll()` 写入先验预测值，若本帧匹配成功则被 `ekf->update(z)` 的后验估计值覆盖（`src/tracker.hpp:262, 316`）。

### 3.2 `KalmanTracker::update()` 五步执行流水线

```mermaid
flowchart LR
    U1["1. smoothParams()<br/>按 alpha=0.3 指数平滑<br/>current_q/r -> target_mode_"]
    U2["2. predictAll()<br/>对每条 Track 执行 EKF predict()<br/>更新 x_pred, P_pri; age++"]
    U3{"detections<br/>是否为空?"}
    U3A["3a. associateAndUpdate()<br/>计算 m×n 马氏距离矩阵 (门控 9.49)<br/>Hungarian::Solve 二分图匹配<br/>命中: 迭代EKF更新(2次), hits++, misses=0<br/>未中轨迹: misses++, hits=0<br/>未配检测: createTrack()"]
    U3B["3b. 空检测分支<br/>全体 tracks_ 执行 misses++<br/>(注意: 未清零 hits!)"]
    U4["4. frames_since_reset_<br/>若 >=0 则加 1"]
    U5["5. manageLifecycle()<br/>状态迁移/删除<br/>+ auto_reset 跳变检测<br/>+ auto_maneuver 动静判别"]

    U1 --> U2 --> U3
    U3 -- "非空" --> U3A --> U4
    U3 -- "空" --> U3B --> U4
    U4 --> U5
```

1. **参数平滑与动静两套模式**（`src/tracker.hpp:241-256`、`config.yaml:36-48`）：
   - `STATIONARY`（静止）：`q_v=0.5, q_size=1.0, r_pos=4.0, r_size=9.0, max_lost=20`。
   - `MOVING`（运动）：`q_v=200.0, q_size=20.0, r_pos=4.0, r_size=9.0, max_lost=5`。
   - 模式切换时以 `transition_alpha = 0.3` 逐帧平滑，直到 `|current_q_v_ - target| < 0.01f` 后贴合目标值。
2. **数据关联与迭代 EKF 更新**（`src/tracker.hpp:267-335`、`extended_kalman_filter.hpp:123-207`）：
   - 新息协方差 $\mathbf{S} = \mathbf{H} \mathbf{P}_{\text{pri}} \mathbf{H}^T + \mathbf{R}$，平方马氏距离 $d_M^2 = (\mathbf{z} - \mathbf{z}_{\text{pred}})^T \mathbf{S}^{-1} (\mathbf{z} - \mathbf{z}_{\text{pred}})$。
   - 若 $d_M^2 < 9.49$（$\chi^2_{4,0.95}$），代价取 $d_M^2$，否则置为 `INF_COST = 1e9`。
   - `HungarianAlgorithm::Solve` 求最小代价匹配后，对 `cost[i][j] < INF_COST` 的配对调用 `ekf->update(z)`（最多 2 轮高斯-牛顿迭代，若残差增大启用 0.5 阻尼，最后以 Joseph 形式更新 $\mathbf{P}_{\text{post}}$）。
   - 命中后记录 `(x_pred[0], x_pred[1])` 到 `history`（上限 50 点）。

### 3.3 轨迹状态机与高级机制（`manageLifecycle`，`src/tracker.hpp:379-464`）

```mermaid
stateDiagram-v2
    [*] --> TENTATIVE : createTrack()
    TENTATIVE --> CONFIRMED : hits >= cf (默认3; reset后10帧内为1)
    TENTATIVE --> [*] : age > 5 或 misses > 0 (删除)
    CONFIRMED --> LOST : 0 < misses <= max_lost (记录 lost_pos)
    CONFIRMED --> [*] : misses > max_lost (删除)
    LOST --> CONFIRMED : hits > 0 (重新命中, 见缺陷F2)
    LOST --> [*] : misses > max_lost (删除)
```

- **Auto-Reset 跳变重置**（`enable_auto_reset_`，仅 `random_fixed` / `random_moving` / `end_moving` 启用）：若本帧有 `CONFIRMED` 轨迹刚转入 `LOST`（`lost_pos` 有效），且存在任意 `TENTATIVE` 轨迹距 `lost_pos` 超过 `jump_distance_px_ = 50` px，则清空全部轨迹，置 `frames_since_reset_ = 0`（随后 10 帧内确认阈值降为 1 帧）并强制切回 `STATIONARY`。
- **Auto-Maneuver 自动动静切换**（`enable_auto_maneuver_`，仅 `random_moving` / `end_moving` 启用）：选取 `hits/(age+1)` 最高的 `CONFIRMED` 轨迹，当 `history.size() >= 20` 时计算最近 20 点的综合位置标准差 $\sqrt{\max(0, \mathrm{Var}(x) + \mathrm{Var}(y))}$；小于 `3.0` px 设 `target_mode_ = STATIONARY`，否则设为 `MOVING`。
  - **配置脱节事实**：`KalmanTracker` 构造函数未读取 `config.yaml:63-65` 的 `auto_maneuver`，而是使用类成员默认值 `20` 与 `3.0`（`src/tracker.hpp:509-510`）；且构造函数查找的 `initial_mode`/`target_mode` 不在 `config.yaml` 中，启动时恒初始化为 `"fixed"`（两项高级机制均关闭，直到串口收到模式指令才开启）。

### 3.4 已确认的两个跟踪器深层逻辑缺陷

1. **缺陷 F2 — 空检测帧未清零 `hits` 导致 `CONFIRMED ↔ LOST` 隔帧抖动**（`src/tracker.hpp:124-127, 395-416`）：
   - `detections` 非空但未匹配时，`associateAndUpdate()` 会执行 `misses++; hits = 0;`（第 322–323 行）；但 `detections.empty()`（无绿灯或 10 ms 超时）时，`update()` 仅执行 `t.misses++` 而**未清零 `hits`**。
   - 结果：第 1 空帧 `CONFIRMED` 转 `LOST`；第 2 空帧 `LOST` 检查 `if (it->hits > 0)` 为真立刻切回 `CONFIRMED`；此后逐帧交替直到 `misses > max_lost`，导致串口在“预测值”与“0”之间隔帧跳变。
2. **缺陷 F3 — `INF_COST` 配对阻塞新轨迹创建与 `auto_reset`**（`src/tracker.hpp:305-334`）：
   - `HungarianAlgorithm::Solve()` 总会输出 $\min(m, n)$ 组配对，即使代价是 `INF_COST = 1e9`。第 312 行更新轨迹时检验了 `cost[i][j] < INF_COST`，但第 328–334 行判断是否给检测新建轨迹时只检查 `a == j`。
   - 结果：在“1 条旧轨迹 + 1 个远处跳变检测”（$m=1, n=1$）场景下，`assignment[0] == 0` 使跳变检测被当成已匹配而**不创建 `TENTATIVE` 轨迹**，进而无法触发 `auto_reset`，只能等旧轨迹丢失满 `max_lost_frames` 帧后才重建。

---

## 四、阶段 4：目标选择与归一化坐标转换

### 4.1 三种目标选择策略对照

源码中定义了 4 个查询接口，但实际职责并不统一：

| 接口 | 源码位置 | 选择规则（仅看 `CONFIRMED`） | 实际调用位置 | 备注 |
|---|---|---|---|---|
| `pickLeftmost(out)` | `src/tracker.hpp:179-197` | `x_pred[0]` 最小（画面最左） | `selectOutput()` 当 `run_mode == "default"` | **实际驱动串口输出与红框** |
| `pickRightmost(out)` | `src/tracker.hpp:159-177` | `x_pred[0]` 最大（画面最右） | `selectOutput()` 其余全部 `run_mode` | **实际驱动串口输出与红框** |
| `bestTrackInfo()` | `src/tracker.hpp:199-217` | `hits / (age + 1)` 最高 | `main.cpp:368`（仅绘制 HUD 与轨迹线） | 多目标时与 `selectOutput` 可能不是同一目标 |
| `bestTrack(out)` | `src/tracker.hpp:135-157` | `hits / (age + 1)` 最高 | **从未被调用** | 冗余接口 |

> **字段语义变化注意**：离开 `Detect` 时，`GreenLight::score` 存的是轮廓面积；经 `pickLeftmost`/`pickRightmost` 填出的 `GreenLight best` 中，`best.score` 被改写为极值 `x` 坐标（`min_x` 或 `max_x`），`best.bbox` 由 `x_pred` 中心和宽高重构为 `(cx - w/2, cy - h/2, w, h)`。

### 4.2 坐标归一化与双分支差异

选中目标后，主线程将像素横坐标 `best.center.x` 映射为无量纲归一化偏差 `cx_norm`（`src/main.cpp:295-298, 341-345`）：

$$\text{cx\_norm} = \mathrm{clamp}\!\left(\frac{\text{best.center.x}}{w} \times 2.0 - 1.0 + \text{serial\_offset},\; -1.0,\; 1.0\right)$$

- **坐标系映射**：画面最左端 `x = 0` → `-1.0`；水平中心 `x = w/2` → `0.0`；最右端 `x = w` → `+1.0`；随后叠加 `serial_offset`（`config.yaml:56` 默认 `+0.1`，注释称正=右偏、负=左偏）并截断至 `[-1.0, 1.0]`。
- **纵坐标去向**：`cy_norm = best.center.y / h * 2.0f - 1.0f` 仅在正常分支计算并传入 `drawStatus()` 显示在画面上，**不发送给下位机**。
- **正常分支与超时分支的细微差异**：
  1. **图像宽度 `w`**：正常分支取 `res.annotated_frame.size().width` 并刷新 `last_w = w`；超时分支使用缓存的 `last_w`（首帧到来前默认 `640`）。
  2. **时间步长 `dt`**：正常分支使用 `res.timestamp - last_ts`，并做异常保护 `if (dt <= 0.0f || dt > 1.0f) dt = 0.005f`（超时分支刚把 `last_ts` 推进到当前时刻，紧接着到达的早期 `res.timestamp` 会导致 `dt <= 0`，正是靠该保护兜底为 5 ms）；超时分支计算 `now - last_ts` 时**未做上限截断**。

---

## 五、旁路消费：状态叠加、GUI、异步录像与运行日志

仅在主循环**正常分支**执行（`src/main.cpp:350-394`）：

1. **无条件绘制**：只要 `tracking == true`，即在 `annotated_frame` 上画红框 `(0,0,255)` 与黄点 `(0,255,255)`（无头且未录像也执行）。
2. **条件叠加（`enable_gui || recorder.enabled()`）**：画绿色 ROI 框（若启用）、`bestTrackInfo().history` 渐变轨迹线与 `drawStatus()` HUD（模式、ID、Hits/Age、`cx`/`cy`、FPS）。
3. **本地 GUI（`enable_gui`）**：显示 `"mask"` 与 `"frame"`；`cv::waitKey(1)` 监听 `'s'` 打印 HSV、`'r'` 重置 HSV。
4. **异步录像（`utils/recorder.hpp:31-89`）**：每 ≥ 2 s 刷新 FPS 并更新跳帧步长 `record_every_ = max(1, round(fps / record_fps_))`；`recorder.push()` 按 `scale = 0.5` 缩放并 `clone()` 入 `rec_q_(2)`，由 `writer_thread_` 懒打开 `data/video/YYYYmmdd_HHMMSS.avi`（`MJPG`, 30 FPS）写盘。
5. **运行日志（`utils/logger.hpp:14-74`）**：仅主线程写入配置快照及 `control_frames`/`result_timeouts` 计数，退出时落盘 `data/log/YYYYmmdd_HHMMSS.log`。
