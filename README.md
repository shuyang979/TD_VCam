# TD VCam (v0.5.1)

用 iPhone 或安卓手机控制 TouchDesigner 的 3D 虚拟相机，支持实时图传取景与影视硬件级全屏触控手柄模式。

Control a TouchDesigner 3D virtual camera from iPhone or Android, with live WebRTC preview and a cinema-grade Fullscreen Touch Gamepad mode.

## v0.5.1 更新亮点 · What’s New

- **新增「回到原点」一键复位功能（TD + 手机双端）**：自动记录每次接入相机的初始位置与焦距；运镜飞远找不到物体时，在手机主界面、全屏取景、全屏手柄或 TD 参数面板点 **回原点 / 相机回到原点** 即可瞬间回到初始机位并平滑重新接手。
- **安卓 WebXR 空间追踪帧率优化（60 Hz 同步）**：将 WebXR 空画布帧缓冲优化为无 MSAA / 无深度缓冲 / 0.25 缩放以大幅削减 GPU 填充开销，同时将手机控制发送与 TD 接收频率从 30 Hz 提升至 60 Hz 即时推送，并在画面中显示实时 XR 帧率。（注：部分安卓机型 ARCore 硬件相机本身锁定 30 fps，关闭手机图传或切换「流畅 640px」可进一步减轻负载。）
- **全屏触控手柄 UI 全面重做**：全新深黑微点阵影视硬件控台设计，配备带 24 刻度盘与实时方向光束的 CNC 质感双摇杆（左蓝移动 / 右琥珀俯仰偏航）、L1/L2 & R1/R2 弧形肩键、流线型中控台（设起点 / 回原点 / 暂停继续 / 倍率分段条 / W-T 变焦推杆 / 录制）及横竖屏双布局适配。
- **全新视觉封面与轻量化组件**：替换全新 `TD VCam` 玻璃拟态视觉封面与网页图标，移除旧版 Pro 加密背景组件，组件体积由 ~8.6 MB 缩减至 ~1.3 MB，全版本 TouchDesigner（含 2025.32820 / 33230 / Non-Commercial）零报错加载。
- **延续 v0.5.0 核心改进**：TD 参数面板按 **第 1 步拖入节点 → 第 2 步启动连接 → 第 3 步连接状态** 排序，原生 COMP/TOP 拖拽槽，连接后热切换相机与画面不断线不卡死，支持 iPhone（不要求激光雷达，iOS 18+ 经 Needle Go）与安卓全机型指引。

## 快速开始

1. 下载并解压 `TD_VCam.zip`，将 `TD_VCam.tox` 拖入 TouchDesigner 网络。
2. **第 1 步 · 拖入场景节点**：把你的 Camera COMP 拖入「相机 COMP（拖入）」，把最终渲染 TOP 拖入「最终画面 TOP（拖入）」。
   - 两个都留空时会自动使用内置演示场景；只拖入相机 COMP 也可以直接用手机「全屏手柄模式」控制。
   - 运镜迷路时可随时点 **相机回到原点** 或手机端 **回原点** 复位机位。
3. **第 2 步 · 启动连接服务**：确保手机与电脑在同一 Wi-Fi、TD 时间线保持播放，点击 **启动 / 打开连接页**。
4. 用 iPhone 或安卓手机扫描电脑页二维码；首次连接按手机页面提示安装并信任该电脑的本地 CA 证书。
5. 进入拍摄页后输入电脑上显示的 4 位小写字母配对码，点 **保存并连接**，摆好手机后点 **设起点并跟随**。
   - 点击顶部手柄图标可随时切换至 **全屏触控手柄模式**（无预览，双手顺滑操控）。

## Quick Start

1. Download and unzip `TD_VCam.zip`, then drag `TD_VCam.tox` into your TouchDesigner network.
2. **Step 1 · Drag Scene Nodes**: Drag your Camera COMP and final output TOP into the slots (leave both empty to try the built-in demo, or drag only a Camera COMP for preview-free Fullscreen Gamepad control). Click **Return Camera to Origin** (or tap **Home** on your phone) anytime to reset framing.
3. **Step 2 · Start Connection**: Connect phone and computer to the same Wi-Fi, keep the TD timeline playing, and click **Start / Open Connection**.
4. Scan the QR code with iPhone or Android. On first connection, follow the phone’s setup instructions to install and trust this computer’s local CA certificate.
5. Enter the 4-letter pairing code shown on the computer, tap **Save & Connect**, and tap **Set Origin & Follow**.
   - Tap the gamepad icon in the top bar anytime for **Fullscreen Gamepad Mode** (preview-free dual-stick camera control).
   - You can hot-swap Camera COMP or Final Output TOP in TD at any time without disconnecting your phone.

## 控制模式与设备支持 · Modes & Compatibility

| 模式 / Mode | 支持设备 / Devices | 说明 / Notes |
| --- | --- | --- |
| **全屏触控手柄（无预览）**<br>Fullscreen Gamepad | 所有 iPhone & 安卓手机<br>All iPhones & Android | 影视控台风格双 360° 摇杆 + L1/L2/R1/R2 肩键 + 回原点 + 变焦/倍率；自动暂停视频预览，低延迟零发热 |
| **手机方向 + 触控移动**<br>Gyro + Touch | 所有支持陀螺仪的 iPhone & 安卓<br>iPhone & Android w/ Gyro | 手机陀螺仪控制转动，配合左摇杆 / 触控移动（需可信 HTTPS） |
| **WebXR 空间追踪（实验）**<br>WebXR 6DoF Tracking | iPhone (ARKit, iOS 18+, 经 Needle Go，**不要求激光雷达**)<br>Android (Chrome + ARCore + 信任 CA 证书) | 手机真实移动与转动驱动虚拟相机（60Hz 同步 + 轻量帧缓冲）；无 ARCore/GMS 的国行安卓或旧版 iOS 请使用上方两种模式 |

## 作者与授权 · Author & Licensing

插件制作 / Created by **@会到奇迹山E-Mons** · [E-Mons.com](https://e-mons.com/)

TD VCam 可免费下载。如需转载、再分发或咨询商用授权，请联系作者。

TD VCam is free to download. Contact the author about redistribution or commercial licensing.

第三方许可 / Third-party notice · [python-qrcode](LICENSE-qrcode.txt)
