# ALVR v20.14.1 for QIYU 3 / QIYU Dream

本目录是把已验证的 [ALVR-QIYU v19.1.1](https://github.com/hallychou/ALVR-QIYU)（官方
ALVR v19.1.1 + 9 个 Qiyu 适配提交）迁移到官方 **ALVR v20.14.1** 版本线的适配工程。

## 1. 版本基线

- 上游基线：`alvr-org/ALVR` tag `v20.14.1`（v20 分支 `a9f6542`）
- 参照实现：`hallychou/ALVR-QIYU` 的 `QIYU` 分支（基于官方 v19 `967f456`，即 v19.1.1）
- 渲染后端移植参考：`PhoneVR-Developers/ALVR-phonevr` 的 `20.6.2` 分支（同样把 v19 C++
  GL 渲染器搬回 client_core 供 C API 客户端使用）
- 设备 SDK：`hallychou/QiyuNativeSDK`（AAR 已内置在本仓库 `QiyuNativeSDK/` 目录）

## 2. 为什么这样迁移

ALVR v20 官方 Android 客户端全面转向 OpenXR（`alvr/client_openxr` + `cargo apk`），但
QIYU 3 / QIYU Dream 设备没有 OpenXR runtime，只有 VrApi 兼容的 Qiyu Native SDK。因此本工程
沿用 v19 的路径：

- 继续使用 `alvr/client_core` 的 **C API**（`alvr_client_core.h`）驱动连接、解码；
- 保留 v19 QIYU 的 `android/` C++/Java 工程（Qiyu SDK 渲染、跟踪、手柄输入、振动手感），
  手柄预测则改为位置/角度解耦的混合自适应框架；与 client_core 交互的部分改写为 v20 API；
- 流式端（PC Streamer）与官方 v20.14.1 完全协议兼容，直接使用官方发布包即可。

另外一个关键点：官方 v20 C API 的 GL 渲染路径由 wgpu 的 GLES 后端实现，它会**自建一套独立
的 EGL 上下文**来包装调用方传入的 GL 纹理。对于 C++ 客户端，这些纹理创建在应用自己的 EGL
上下文里，两者不共享，因此画面永远渲染不进去（表现为黑屏），串流时导入 AHardwareBuffer 的
路径也会失败。官方仓库中这条 C API 路径没有真实消费者；PhoneVR 的 v20 分支选择把 v19 的
C++ 渲染器搬回 client_core。本工程采用同样的做法。

## 3. v19.1.1 → v20.14.1 主要 API 变化

| v19.1.1 (ALVR-QIYU) | v20.14.1 (本工程) | 说明 |
| --- | --- | --- |
| `alvr_path_string_to_hash` | `alvr_path_string_to_id` | 输入路径字符串 ID |
| `alvr_initialize(vm, ctx, w, h, rates, n, ext_decoder)` | `alvr_initialize_logging()` + `alvr_initialize_android_context(vm, ctx)` + `alvr_initialize(AlvrClientCapabilities)` | 初始化拆分，能力声明改为结构体 |
| `AlvrEvent::CreateDecoder { codec }` | `AlvrEvent::DecoderConfig { codec }` | 事件改名 |
| `AlvrEvent::NalReady` | 无（解码器全部内置） | v20 解码器完全由 client_core 管理 |
| 事件 `StreamingStarted` 字段 `fps`、`oculus_foveation_level`、`extra_latency`、`controller_prediction_multiplier` | `refresh_rate_hint`、`enable_foveated_encoding`、`enable_hdr`、`encoding_gamma` | 设置类字段移入会话设置 JSON |
| `alvr_send_views_config(fov, ipd)` | `alvr_send_view_params(AlvrViewParams[2])` | FOV+IPD 改为每眼位姿+FOV |
| `alvr_send_tracking(target_ns, motions, n, left_hand, right_hand)` | `alvr_send_tracking(poll_ns, motions, n, hand_skeletons, eye_gazes)` | QIYU 无手部骨架/眼动，传 `nullptr` |
| `alvr_get_frame(out_buf) -> i64` | `alvr_get_frame(out_ts_ns, out_buf) -> bool` | 时间戳与帧指针分开返回 |
| `alvr_report_compositor_start(ts)` | `alvr_report_compositor_start(ts, out_view_params[2])` | 返回服务端协商后的视图参数（含 FOV） |
| `alvr_start_stream_opengl(tex, len)` | `alvr_start_stream_opengl(AlvrStreamConfig)` | 分辨率/foveation 由配置结构传入 |
| `alvr_render_stream_opengl(buf, indices)` | `alvr_render_stream_opengl(buf, AlvrStreamViewParams[2])` | 每眼带 swapchain index、重投影旋转、FOV |
| `alvr_render_lobby_opengl(eye_inputs, indices)` | `alvr_render_lobby_opengl(AlvrLobbyViewParams[2], background)` | 每眼结构含位姿+FOV |
| `AlvrDeviceMotion { orientation, position }` | `AlvrDeviceMotion { pose: AlvrPose }` | 位姿嵌套一层 |
| 无 | `alvr_create_decoder_auto(codec)` | 新增：按服务端协商的设置自动建解码器 |
| `alvr_get_prediction_offset_ns`（v19 已有） | `alvr_get_prediction_offset_ns` / `alvr_get_capped_prediction_offset_ns` | 原始延迟与受 `max_prediction_ms` 限制的预测时长 |
| `alvr_send_tracking(...)` | `alvr_send_tracking_with_predicted_controllers(...)` | QIYU 已自行预测手柄姿态时跳过 client_core 二次外推；速度仍保留 |
| 无 | `alvr_hud_message` / `alvr_update_hud_message_opengl` | 大厅 HUD 提示信息 |

## 4. 代码改动清单

### Rust（`alvr/client_core/`）

- 新增导出 `alvr_get_prediction_offset_ns()` 和 `alvr_get_capped_prediction_offset_ns()`；
  后者返回 `min(平均总管线延迟, max_prediction_ms)`，不改变原始延迟接口语义；
- 新增导出 `alvr_send_tracking_with_predicted_controllers()`：只跳过左右手柄姿态的
  client_core 二次外推，仍应用速度倍率并传递线速度/角速度；原有
  `alvr_send_tracking()` 路径和桌面端直接调用保持原行为；
- 新增导出 `alvr_create_decoder_auto(AlvrCodec)`：从 `alvr_get_settings_json` 缓存的会话设置
  中取出 `force_software_decoder`、`max_buffering_frames`、`buffering_history_weight`、
  `mediacodec_extra_options`（默认含 QTI 低延迟解码选项），与 DecoderConfig 事件里的 codec、
  CSD 数据一起构造解码器，C++ 侧无需解析 JSON；`alvr_create_decoder` 的公共逻辑抽为
  `create_decoder_from_config()`；
- **GL 渲染后端替换为移植回 v19 的 C++ 渲染器**：`cpp/`（gl_render_utils、tinygltf、
  gltf lobby 房间、ffr/srgb pass）由 build.rs 用 NDK clang 编译进 `libalvr_client_core.so`，
  新增 `src/opengl.rs` 桥接（手工 extern 声明，无需 bindgen/libclang）。渲染直接发生在调用方
  当前的 EGL 上下文中，lobby 房间与串流画面恢复 v19 行为，黑屏问题消除；
- `alvr_start_stream_opengl` 在 C++ 只传布尔开关时，自动从会话设置补齐注视点编码参数；
- HUD 文本在渲染线程懒上传到 lobby 纹理（`update_hud_message` 可由任意线程调用）；
- `alvr/client_core/Cargo.toml` 增加 `glyph_brush_layout` 与 `cc`/`walkdir` 构建依赖。

### C++（`android/app/src/main/cpp/cpp_main.cpp`）

- 全部按上表改写 client_core 调用；
- `StreamingStarted_Body` 不再存在，改为 `NativeContext` 中的 `streamViewWidth/Height`、
  `refreshRate`、`enableFoveatedEncoding`、`enableHdr` 字段；
- FOV/IPD 上报改为 `alvr_send_view_params`（眼位姿按 v19 的坐标翻转约定生成：位置取负、
  四元数 w 取负）；
- 解码器生命周期：`DecoderConfig` 事件 → `alvr_create_decoder_auto`；`StreamingStopped` →
  `alvr_destroy_decoder`；
- 流渲染使用 `alvr_report_compositor_start` 返回的 FOV；重投影旋转为恒等（无客户端重投影）；
- `AlvrClientCapabilities.foveated_encoding = true`：必须与服务端默认开启的 foveated encoding
  协商一致，否则每次驱动重启后的首连都会因 OpenVR 配置不一致再次触发 SteamVR 重启循环；
  流配置的 `enable_foveation` 跟随协商结果，C++ 渲染器内置 ffr 解压缩 pass；
- 头显预测使用受 `max_prediction_ms` 限制的目标时刻；调用
  `qiyu_PredictHeadPose` 前扣除前序处理耗时，只预测到目标时刻剩余的时间；
- 手柄位置与角度独立进行混合自适应预测：位置使用共享三轴导数的一欧元滤波器，按速度连续调整
  滤波与预测权重，并以基于 `dt` 的时间常数更新位置、速度和加速度估计；按速度方向归一化的制动
  权重会连续缩短预测时长。角度使用随 `dt` 和角速度调整截止频率的四元数低通，并先滤波角速度/
  角加速度再积分预测；检测到反向角加速度时平滑收敛预测时长。采样间隔超过 100ms 时重置滤波状态，
  避免断样后的旧状态影响新预测；位置外推偏移最多 25cm、角度外推最多 90°，非有限或无效四元数
  样本会被拒绝而不发送；
- 手柄的预测时长从目标显示时刻减去控制器数据采样时刻计算；滤波器仍用实际采样时刻计算
  `dt`。已预测的头显/手柄姿态通过 `alvr_send_tracking_with_predicted_controllers` 按目标显示时刻
  标记，避免帧时间戳落后于姿态；client_core 不再二次外推手柄姿态，但速度仍保留；
  头显速度保持为零，避免额外重投影；
- ATW 位姿查找增加兜底：无精确匹配时使用最新的预测位姿，避免 `headPoseState` 退化为零位姿
  导致画面钉死；
- `CTX.running` / `CTX.streaming` 改为 `std::atomic<bool>`，消除跨线程数据竞争；
- 增加 `[STREAM]` / `[DECODER]` / `[FRAME]` / `[TRACKING]` 低频 logcat 日志便于排障。
- Rust 桥接层增加 `[GL]` / `[STREAM-RUST]` 日志（含分辨率与 foveation 参数），这些日志会经
  控制通道上报到服务端 dashboard（需在服务端开启 "Client log report level"）。
- 保留 v19 已验证的 QIYU 坐标翻转、振动手感合并、`qiyu_SetFoveation` 硬件注视点、
  三缓冲、`g_fTrackingOffset` 等；旧 Jerk 估计和五阶手柄轨迹预测模块不再编入 Android 客户端；
- 渲染目标级 QCOM foveation 保持关闭（沿用 v19 最后一个提交 "Disable foveated rendering"）。

### Android 工程

- 从 ALVR-QIYU 完整迁移 `android/`（AGP 7.3.0 / Gradle 7.4 / NDK 25.1.8937393 / SDK 33）；
- `versionName` 改为 `20.14.1-qiyu`，`versionCode` 141；
- 增加 aliyun maven 镜像，便于国内网络构建；
- Qiyu SDK 的 6 个 AAR 以内置目录 `QiyuNativeSDK/QiyuNativeSDK/Lib` 提供（等价于原工程的
  git submodule）。

## 5. 构建指南（Windows）

### 5.1 工具链

- JDK 17（本项目验证：`jdk-17.0.4.1`）
- Rust stable（`x86_64-pc-windows-gnu`）+ target `aarch64-linux-android`
- Android SDK：platform-tools、platforms;android-33、build-tools;33.0.0、cmake;3.22.1、
  ndk;25.1.8937393
- `cbindgen`（用于生成 `alvr_client_core.h`）

本机环境若需经代理访问外网，请先保证 git/cargo/gradle 均能联网。

### 5.2 编译 client_core

```powershell
$env:ANDROID_NDK_HOME = "Z:\ALVR_Qiyu3_v20.x\android-sdk\ndk\25.1.8937393"
$BIN = "$env:ANDROID_NDK_HOME\toolchains\llvm\prebuilt\windows-x86_64\bin"
$env:CARGO_TARGET_AARCH64_LINUX_ANDROID_LINKER = "$BIN\aarch64-linux-android26-clang.cmd"
$env:CARGO_TARGET_AARCH64_LINUX_ANDROID_AR = "$BIN\llvm-ar.exe"
$env:CC_aarch64_linux_android = "$BIN\aarch64-linux-android26-clang.cmd"
$env:CXX_aarch64_linux_android = "$BIN\aarch64-linux-android26-clang++.cmd"
$env:AR_aarch64_linux_android = "$BIN\llvm-ar.exe"

cd alvr\alvr\client_core
cargo build --release --no-default-features --target aarch64-linux-android
```

将 `libalvr_client_core.so`（可再拷贝 `.a`）复制到 `alvr/build/alvr_client_core/arm64-v8a/`，
并在 client_core 目录下执行：

```powershell
cbindgen --output ..\..\..\build\alvr_client_core\alvr_client_core.h
```

Rust client_core 库与生成的 C API 头文件必须一起更新；新增或修改 C API 后，先重建库并重新
生成头文件，再构建 APK。否则可能因预编译库缺少新 API 符号而在 Android 链接阶段失败。

> 需要先 `git submodule update --init openvr`（或手工检出 openvr 到 `openvr/`），
> `alvr_session` 的 build.rs 依赖 OpenVR 头文件。

### 5.3 编译 APK

```powershell
$env:JAVA_HOME = "C:\Program Files\Java\jdk-17.0.4.1+1"
$env:ANDROID_HOME = "Z:\ALVR_Qiyu3_v20.x\android-sdk"
$env:ANDROID_NDK_HOME = "Z:\ALVR_Qiyu3_v20.x\android-sdk\ndk\25.1.8937393"

cd alvr\android
.\gradlew.bat assembleRelease
```

产物：

- `alvr/android/app/build/outputs/apk/Stable/release/app-Stable-release.apk`
- `alvr/android/app/build/outputs/apk/Nightly/release/app-Nightly-release.apk`

推送到 `master` 或创建针对 `master` 的 Pull Request 时，GitHub Actions 会自动构建这两个 APK；
也可以在 Actions 页面手动运行 **Build QIYU Android client**。完成后从运行记录下载
`qiyu-android-apks` artifact。工作流只编译 Android 客户端及其 `client_core`，不构建 Windows 服务端。
CI 使用 `cargo xtask build-client-lib --release --no-stdcpp`：Android C++ 代码已静态链接 libc++，
因此需关闭额外的 `libc++_shared.so` 链接，避免 APK 启动时缺少该运行库。
APK 使用项目配置的 debug 签名，仅供测试。

仓库根目录的 `dist/` 已放有本机构建结果：
`dist/alvr_client_qiyu_v20.14.1.apk`（debug keystore 签名，仅供测试）。

## 6. 使用

1. PC 端安装官方 **ALVR v20.14.1** Streamer（协议与本客户端一致，无需修改）：
   https://github.com/alvr-org/ALVR/releases
2. 用 `adb install` 或 SideQuest 把客户端 APK 装到 QIYU 3 / QIYU Dream（含 Legion VR700）；
3. 首次运行允许麦克风权限，PC 与头显同一网络下在 Streamer 中信任设备即可。

## 7. 已知限制与说明

- **Stable 包覆盖安装失败**：Stable 包名是 `alvr.client.quest`，与旧版 ALVR-QIYU（作者私钥
  签名）签名不一致，需先卸载旧版再安装；Nightly（包名带 `.nightly`）可与旧版共存。
- **真机排障建议**：如遇黑屏/断连，请抓取客户端日志后反馈：
  `adb logcat -c && adb logcat -s "ALVR NATIVE:I" RustStdoutStderr:I AndroidRuntime:E libc:E DEBUG:E *:S`，
  以及服务端 dashboard 的完整会话日志。
- 手柄预测不再使用旧五阶手柄轨迹回归与 jerk 估计模块；当前采用位置/角度分离的混合自适应
  预测。运动阈值、滤波参数和不同状态的预测比例目前固定在 C++ 实现中；滤波更新会适配采样 `dt`，
  采样中断超过 100ms 时重新初始化状态。低频 `[TRACKING]` 日志包含控制器数据读取耗时和预测时域；
  QIYU `qiyu_ControllerData` 没有源样本时间戳，因此无法仅凭客户端查询时刻判断 SDK 内部缓存数据的
  实际年龄；读取耗时是诊断指标，不等同于传感器数据年龄。
- QIYU 无手部骨架/眼动数据，`alvr_send_tracking_with_predicted_controllers` 的骨架和眼动参数传空；
  服务端手追踪相关功能不可用。
- `eventsThread` 与渲染线程共享 `CTX.streaming` 标志，沿用 v19 的实现（未加锁）。
  在官方 v19.1.1 QIYU 版本上已长期运行稳定，如需严格化可改为 `std::atomic<bool>`。
- 硬件注视点渲染（`qiyu_SetFoveation`）当前在服务端开启 foveated encoding 时使用 `FL_High`，
  否则 `FL_None`。
- 触觉：v20 服务端用设备路径（`/user/hand/{left,right}`）标识触觉目标，客户端按
  `RIGHT_HAND_ID` 区分左右手柄。
- 有线串流：v20 通过服务端 adb 发现设备。本 fork 包名为 `alvr.client.quest(.nightly)`，
  需在 dashboard 的 Devices 页开启 Wired client，并在 Connection 设置里把
  "Wired client type" 设为 Custom 并填入对应包名（或改代码 applicationId 为 `alvr.client`）。

## 8. 目录结构

```text
alvr/                         # 官方 v20.14.1 + 上述改动（qiyu-v20 分支）
├── alvr/client_core/         # C API 扩展
│   ├── cpp/                  # 移植回 v19 的 C++ GL 渲染器
│   ├── resources/            # lobby 房间 gltf / 字体
│   └── src/opengl.rs         # 渲染桥接
├── android/                  # QIYU Android 客户端（C++/Java）
├── QiyuNativeSDK/            # Qiyu Native SDK AAR（内置）
└── openvr/                   # OpenVR 头文件子模块（仅构建期使用）
dist/                         # 构建好的客户端 APK
```
