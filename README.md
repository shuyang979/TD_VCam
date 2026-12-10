# TD VCam (v0.5.0)

用 iPhone 或安卓手机控制 TouchDesigner 的 3D 虚拟相机，支持实时图传取景与无预览全屏触控手柄模式。

Control a TouchDesigner 3D virtual camera from iPhone or Android, with live WebRTC preview and a preview-free Fullscreen Touch Gamepad mode.

## v0.5.0 更新亮点 · What’s New

- **清晰操作顺序 + 原生拖拽接入**：参数面板重排为 **第 1 步 · 拖入场景节点 → 第 2 步 · 启动连接服务 → 第 3 步 · 连接状态**；`相机 COMP` 与 `最终画面 TOP` 改为原生可拖拽节点槽（默认留空，都留空时仍自动提供内置演示场景）。
- **连接后热切换不掉线、不卡死**：手机连接后再拖入或更换相机 COMP / 最终画面 TOP 不再重启本地服务器或断开 WebSocket；同时加固了手机端握手超时与重连逻辑，支持仅拖入相机 COMP（无预览）进行控制。
- **新增「全屏触控手柄模式」（无预览）**：模拟双摇杆掌机手柄全屏操控（左摇杆 360° 空间移动 + 升降肩键，右摇杆俯仰偏航 + 滚转肩键，中控台提供设起点/暂停、移动倍率、焦距 W/T 连续变焦与 Take 录制），打开时自动暂停图传以降低延迟和发热；亦支持「陀螺仪 + 左摇杆」切换。
- **非 LiDAR iPhone 与安卓兼容性优化及清晰说明**：
  - iPhone 空间追踪（经 Needle Go）**不要求激光雷达（LiDAR）**，支持 ARKit 的 iOS 18+ 机型即可尝试；并解除 Safari 强制弹窗，可一键跳过直接进入全屏手柄 / 触控 / 陀螺仪模式。
  - 修复安卓 Chrome WebXR 图层兼容性，补充安卓本地 CA 证书安装步骤；对无 ARCore / Google 服务的安卓机型在手机页面给出明确说明并一键切换至全屏手柄或陀螺仪模式。

## 快速开始

1. 下载并解压 `TD_VCam.zip`，将 `TD_VCam.tox` 拖进 TouchDesigner 网络。
2. **第 1 步 · 拖入场景节点**：把你的 Camera COMP 拖入「相机 COMP（拖入）」，把最终渲染 TOP 拖入「最终画面 TOP（拖入）」。
   - 两个都留空时会自动使用内置演示场景；只拖入相机 COMP 也可以直接用手机「全屏手柄模式」控制。
3. **第 2 步 · 启动连接服务**：确保手机与电脑在同一 Wi-Fi、TD 时间线保持播放，点击 **启动 / 打开连接页**。
4. 用 iPhone 或安卓手机扫描电脑页二维码；首次连接按手机页面提示安装并信任该电脑的本地 CA 证书。
5. 进入拍摄页后输入电脑上显示的 4 位小写字母配对码，点 **保存并连接**，摆好手机后点 **设起点并跟随**。
   - 点击顶部手柄图标可随时切换至 **全屏触控手柄模式**（无预览，双手顺滑操控）。

## Quick Start

1. Download and unzip `TD_VCam.zip`, then drag `TD_VCam.tox` into your TouchDesigner network.
2. **Step 1 · Drag Scene Nodes**: Drag your Camera COMP and final output TOP into the slots (leave both empty to try the built-in demo, or drag only a Camera COMP for preview-free Fullscreen Gamepad control).
3. **Step 2 · Start Connection**: Connect phone and computer to the same Wi-Fi, keep the TD timeline playing, and click **Start / Open Connection**.
4. Scan the QR code with iPhone or Android. On first connection, follow the phone’s setup instructions to install and trust this computer’s local CA certificate.
5. Enter the 4-letter pairing code shown on the computer, tap **Save & Connect**, and tap **Set Origin & Follow**.
   - Tap the gamepad icon in the top bar anytime for **Fullscreen Gamepad Mode** (preview-free dual-stick camera control).
   - You can hot-swap Camera COMP or Final Output TOP in TD at any time without disconnecting your phone.

## 控制模式与设备支持 · Modes & Compatibility

| 模式 / Mode | 支持设备 / Devices | 说明 / Notes |
| --- | --- | --- |
| **全屏触控手柄（无预览）**<br>Fullscreen Gamepad | 所有 iPhone & 安卓手机<br>All iPhones & Android | 双 360° 模拟摇杆 + 升降/滚转肩键 + 变焦/倍率；自动暂停视频预览，低延迟零发热 |
| **手机方向 + 触控移动**<br>Gyro + Touch | 所有支持陀螺仪的 iPhone & 安卓<br>iPhone & Android w/ Gyro | 手机陀螺仪控制转动，配合左摇杆 / 触控移动（需可信 HTTPS） |
| **WebXR 空间追踪（实验）**<br>WebXR 6DoF Tracking | iPhone (ARKit, iOS 18+, 经 Needle Go，**不要求激光雷达**)<br>Android (Chrome + ARCore + 信任 CA 证书) | 手机真实移动与转动驱动虚拟相机；无 ARCore/GMS 的国行安卓或旧版 iOS 请使用上方两种模式 |

## 作者与授权 · Author & Licensing

插件制作 / Created by **@会到奇迹山E-Mons** · [E-Mons.com](https://e-mons.com/)

TD VCam 可免费下载。如需转载、再分发或咨询商用授权，请联系作者。

TD VCam is free to download. Contact the author about redistribution or commercial licensing.

第三方许可 / Third-party notice · [python-qrcode](LICENSE-qrcode.txt)
