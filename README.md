<div align="center">

<img src="docs/images/cover.png" alt="TD VCam Cover" width="760" />

<h1>TD VCam</h1>

<p>
  <strong>用 iPhone 或安卓手机无线控制 TouchDesigner 3D 虚拟相机</strong><br/>
  <sub>Wireless Mobile Virtual Camera Controller for TouchDesigner · iPhone &amp; Android</sub>
</p>

<p>
  <a href="https://github.com/shuyang979/TD_VCam/releases/latest">
    <img src="https://img.shields.io/badge/Release-v0.7.0-2563eb?style=flat-square" alt="v0.7.0" />
  </a>
  <img src="https://img.shields.io/badge/TouchDesigner-2025%2B-0f172a?style=flat-square" alt="TouchDesigner 2025+" />
  <img src="https://img.shields.io/badge/Gamepad%20Skins-5%20Themes-e11d48?style=flat-square" alt="5 Gamepad Skins" />
  <img src="https://img.shields.io/badge/Preview-WebRTC%20Live%20Hot--Swap-0284c7?style=flat-square" alt="WebRTC Hot-Swap" />
</p>

</div>

---

## 界面预览 · Visual Showcase

### 1. 全屏触控手柄 · 5 套硬件主题皮肤（无预览 · 零延迟）
> 模拟专业无线跟焦控台，内置 **5 套一键切换硬件皮肤**（含经典红球头摇杆 **街机电玩** 与日间 **极地白银**），支持 **横屏 / 竖屏** 双布局、双 360° 虚拟摇杆、L1/L2 升降与 R1/R2 滚转肩键、一键 **开始跟随 / 回到原点**、移动倍率与 W–T 焦距推杆；所有 iPhone 与安卓手机均流畅可用。

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/images/skin-arcade.png" alt="Retro Arcade Red Stick Skin" width="100%" /><br/>
      <sub><b>街机电玩 · 红球头摇杆</b> · Retro Arcade</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/images/skin-titanium.png" alt="Titanium Cobalt Skin" width="100%" /><br/>
      <sub><b>钛金钴蓝（默认）</b> · Titanium Cobalt</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/images/skin-glacier.png" alt="Glacier Studio Light Skin" width="100%" /><br/>
      <sub><b>极地白银 · 日间银白</b> · Glacier Studio</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/images/skin-tactical.png" alt="Tactical Night Vision Skin" width="100%" /><br/>
      <sub><b>夜视碧绿 · 光学刻度</b> · Tactical Night</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/images/skin-cine.png" alt="Cinema Matte Monochrome Skin" width="100%" /><br/>
      <sub><b>暗室徕卡 · 极简黑白</b> · Cinema Matte</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/images/gyro-deck.png" alt="3-Axis Horizon-Lock Gyro + Clutch Deck" width="100%" /><br/>
      <sub><b>三轴云台陀螺仪控台</b> · Horizon-Lock Gyro &amp; Clutch</sub>
    </td>
  </tr>
</table>

### 2. 桌面连接页 · 扫码自动配对
> 全新极简 `TD VCam` 图标与清晰三栏指引：实时展示接入的相机 / 画面节点、扫码自动携带一次性局域网配对码（无需手输），支持私密局域网免密直连与端口冲突自动避让。

<div align="center">
  <img src="docs/images/dashboard.png" alt="Desktop Connection Dashboard" width="820" />
</div>

### 3. 图传档位零断连热切换 & 手机引导页
> 面板内三段式按钮（**流畅 640 / 均衡 960 / 清晰 1280**）即时调整图传分辨率与码率，**不断连、不重建 WebRTC**；同时在手机设置页提供自动配对标识与 iOS Safari 刷新提示。

<table>
  <tr>
    <td width="58%" align="center">
      <img src="docs/images/quality-hotswap.png" alt="In-Place Quality Hot-Swap" width="100%" /><br/>
      <sub><b>图传档位零断连热切换</b> · Live Quality Hot-Swap</sub>
    </td>
    <td width="42%" align="center">
      <img src="docs/images/setup-ios-hint.png" alt="Phone Setup and iOS Safari Refresh Hint" width="100%" /><br/>
      <sub><b>手机引导页 · 自动配对与 iOS 刷新提示</b> · Setup &amp; iOS Tip</sub>
    </td>
  </tr>
</table>

---

## v0.7.0 核心更新 · What’s New

- **全屏触控手柄新增 5 套硬件皮肤**：顶部一键切换 **钛金钴蓝 / 街机电玩（经典红球头摇杆）/ 暗室徕卡 / 夜视碧绿 / 极地白银（日间浅色）**，自动记忆偏好。
- **「手机方向 + 触控移动」体验全面重做（三轴云台化）**：
  - 默认开启 **地平线锁定（防歪斜）**，消除手持自然倾角引起的画面歪斜；
  - 新增 **四元数微抖滤波** 与 **陀螺仪灵敏度（0.5× / 1× / 1.5× / 2×）**；
  - 全屏控台右侧升级为 **实时人工地平线指示器 + 大面积「按住离合」垫**（按住冻结朝向调整手腕握姿，松手无缝接续，轻松 360° 摇拍）。
- **修复 Needle Go 切换非空间模式跳回 Safari**：在 Needle Go 内切换触控 / 陀螺仪模式时静默保活底层 XR 会话，不再关闭 AR 容器退回浏览器，所有模式留在 App 内自由切换。
- **修复 iOS Safari 横屏锁定下的滑动粘连与竖版弹窗**：所有移动端下拉菜单统一替换为随 `LockedDisplay` 同步旋转的纯 DOM 浮层选择器；界面旋转 90° 时启用逻辑轴惯性滚动，彻底消除右侧参数栏滑动卡顿粘连感。
- **操作精简化与视觉打磨**：
  - 合并冗余的「设起点并跟随」与「重新接手」为一键 **「开始跟随 / 暂停跟随」**（自动设当前姿态为基准，未启动追踪时自动一并启动），与 **「回原点」** 分工清晰；
  - iPhone 入口选择弹窗重构为两个完全平级的对称模式卡片，取消偏向性主次配色；
  - TD 插件节点边框同步校准为深皇家蓝（`color 0.05 0.06 0.52`），封面比例贴合 4:3；
  - 补充安卓 WebXR `updateTargetFrameRate` 高刷请求（并透明说明 ARCore 相机硬件管线 30 fps 限制与 TD 侧 60 fps 平滑插值）。

---

## 三步快速上手 · Quick Start

### 中文步骤
1. **下载与拖入节点**：前往 [Releases](https://github.com/shuyang979/TD_VCam/releases/latest) 下载并解压 `TD_VCam.zip`，将 `TD_VCam.tox` 拖入 TouchDesigner。
2. **第 1 步 · 拖入场景节点**：把你的 Camera COMP 拖入 **相机 COMP（拖入）**，把最终渲染 TOP 拖入 **最终画面 TOP（拖入）**。
   - 两个都留空时自动使用内置演示场景；只拖入相机 COMP 也可配合 **全屏手柄模式** 看着电脑屏幕运镜。
   - 连接后随时可更换相机或画面节点，**不会断开手机**；运镜迷路时可随时点 **相机回到原点** 或手机端 **回原点** 复位。
3. **第 2 步 · 启动并扫码**：保持手机与电脑在同一 Wi-Fi、TD 时间线播放，点 **启动 / 打开连接页** 并用手机扫码。
   - 端口被占用会自动避让，扫码自动携带一次性配对码无需手输（家庭 / 工作室私密 Wi-Fi 也可关闭第 2 步的「需要配对码」实现 Needle Go 免密直连）。
   - 点 **开始跟随** 即以当前握姿无缝接手，点顶部手柄图标可随时进入 **全屏手柄（5 套皮肤）** 或 **陀螺仪云台控台**。

### English Steps
1. **Download & Load**: Download and unzip `TD_VCam.zip` from [Releases](https://github.com/shuyang979/TD_VCam/releases/latest), then drag `TD_VCam.tox` into TouchDesigner.
2. **Step 1 · Drag Scene Nodes**: Drag your Camera COMP and final output TOP into the slots (leave both empty for the built-in demo, or drag only a Camera COMP for Fullscreen Gamepad control). Hot-swap nodes anytime without disconnecting, and tap **Home / Return Camera to Origin** anytime to reset framing.
3. **Step 2 · Start & Scan**: Keep phone and computer on the same Wi-Fi with TD timeline playing, click **Start / Open Connection**, and scan the QR code (port conflicts are auto-avoided and QR codes auto-pair with zero typing). Tap **Start Following**, or open **Fullscreen Gamepad** (5 skins) / **Horizon-Lock Gyro Console**.

---

## 控制模式与设备支持 · Modes & Compatibility

| 模式 / Mode | 支持设备 / Devices | 说明 / Notes |
| --- | --- | --- |
| **全屏触控手柄（5 套皮肤）**<br/>Fullscreen Gamepad | 所有 iPhone &amp; 安卓手机<br/>All iPhones &amp; Android | 钛金钴蓝 / 街机电玩红摇杆 / 暗室徕卡 / 夜视碧绿 / 极地白银；双 360° 摇杆 + 肩键 + 回原点 + 变焦/倍率，无预览低延迟 |
| **三轴云台陀螺仪 + 左摇杆**<br/>Horizon-Lock Gyro + Stick | 所有支持陀螺仪的 iPhone &amp; 安卓<br/>iPhone &amp; Android w/ Gyro | 地平线锁定防歪斜 + 0.5×–2× 灵敏度 + 右手「按住离合」垫自由调握姿（需可信 HTTPS） |
| **WebXR 空间追踪（实验）**<br/>WebXR 6DoF Tracking | iPhone (ARKit, iOS 18+, 经 Needle Go，**不要求激光雷达**)<br/>Android (Chrome + ARCore + 信任 CA 证书) | 手机真实位移与转动驱动虚拟相机；Needle Go 内切换其他模式不再跳回 Safari；无 ARCore/GMS 机型请用上方两种模式 |

---

## 常见问题 · Troubleshooting

- **iPhone 提示「此连接非私人连接」点「访问网站」后卡在空白 / 加载？**
  这是 iOS Safari 对未信任自签名证书的常见表现：点「访问网站」后 **手动点一下 Safari 地址栏右下角刷新按钮 `↻`** 即可进入；强烈建议按设置页安装并开启「完全信任」本机 CA 证书以永久消除弹窗。
- **安卓机开启 WebXR 空间追踪还是 30 帧？**
  v0.7.0 已请求 `session.updateTargetFrameRate()` 最高帧率并使用轻量 0.25× 帧缓冲，但大多数安卓手机的 **Chrome + ARCore 底层相机采集管线硬件锁定在 30 fps**（WebXR 标准未开放 ARCore 60fps CameraConfig 接口）。TouchDesigner 端仍会以 **60 fps 平滑插值** 驱动虚拟相机；若需要原生 60 Hz 零延迟操控，推荐使用 **全屏触控手柄** 或 **三轴云台陀螺仪**。
- **默认端口 9030 / 9031 / 9032 被占用怎么办？**
  `Ports / 端口` 页默认开启 **端口冲突自动避让**，启动时自动顺延分配空闲端口并同步更新二维码与地址。

---

## 作者与授权 · Author & Licensing

<p>
  <img src="docs/images/icon.png" alt="TD VCam Icon" width="28" align="absmiddle" />
  &nbsp;插件制作 / Created by <strong>@会到奇迹山E-Mons</strong> · <a href="https://e-mons.com/">E-Mons.com</a>
</p>

TD VCam 可免费下载。如需转载、再分发或咨询商用授权，请联系作者。  
TD VCam is free to download. Contact the author about redistribution or commercial licensing.

第三方许可 / Third-party notice · [python-qrcode](LICENSE-qrcode.txt)
