<div align="center">

<img src="docs/images/cover.png" alt="TD VCam Cover" width="760" />

<h1>TD VCam</h1>

<p>
  <strong>用 iPhone 或安卓手机无线控制 TouchDesigner 3D 虚拟相机</strong><br/>
  <sub>Wireless Mobile Virtual Camera Controller for TouchDesigner · iPhone &amp; Android</sub>
</p>

<p>
  <a href="https://github.com/shuyang979/TD_VCam/releases/latest">
    <img src="https://img.shields.io/badge/Release-v0.6.0-2563eb?style=flat-square" alt="v0.6.0" />
  </a>
  <img src="https://img.shields.io/badge/TouchDesigner-2025%2B-0f172a?style=flat-square" alt="TouchDesigner 2025+" />
  <img src="https://img.shields.io/badge/Platform-iOS%20%26%20Android-1d4ed8?style=flat-square" alt="iOS & Android" />
  <img src="https://img.shields.io/badge/Preview-WebRTC%20Live%20Hot--Swap-0284c7?style=flat-square" alt="WebRTC Hot-Swap" />
</p>

</div>

---

## 界面预览 · Visual Showcase

### 1. 深灰钛金 + 钴蓝全屏触控手柄（无预览 · 低延迟）
> 模拟专业无线跟焦控台，支持 **横屏 / 竖屏** 双布局、双 360° 虚拟摇杆（移动 / 俯仰偏航）、L1/L2 升降与 R1/R2 滚转肩键、一键 **回原点**、移动倍率与 W–T 焦距推杆；打开后自动暂停手机预览以获得最低操控延迟，所有 iPhone 与安卓手机均流畅可用。

<table>
  <tr>
    <td width="68%" align="center">
      <img src="docs/images/gamepad-landscape.png" alt="Fullscreen Gamepad Landscape" width="100%" /><br/>
      <sub><b>横屏双摇杆控台</b> · Landscape Dual-Stick Console</sub>
    </td>
    <td width="32%" align="center">
      <img src="docs/images/gamepad-portrait.png" alt="Fullscreen Gamepad Portrait" width="100%" /><br/>
      <sub><b>竖屏单手/双手布局</b> · Portrait Layout</sub>
    </td>
  </tr>
</table>

### 2. 桌面连接页 · 扫码自动配对
> 全新极简 `TD VCam` 图标与清晰三栏指引：查看当前接入的相机/画面节点、扫码自动携带一次性局域网配对码（无需手输），并支持私密局域网一键关闭配对码实现免密直连。

<div align="center">
  <img src="docs/images/dashboard.png" alt="Desktop Connection Dashboard" width="820" />
</div>

### 3. 图传档位无断连热切换 & 手机首次设置引导
> 面板内三段式按钮（**流畅 640 / 均衡 960 / 清晰 1280**）即时调整图传分辨率与码率，**不中断连接、不重建 WebRTC**；同时在手机设置页提供自动配对状态提示与 iOS Safari 刷新指引。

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

## v0.6.0 核心更新 · What’s New

- **图传档位零断连热切换**：将 `流畅 640 / 均衡 960 / 清晰 1280` 升级为三段式快捷按钮，通过现有 WebSocket 信令即时生效，切档位不再断连或黑屏重连。
- **修复安卓 WebXR 切档位与下拉菜单卡死**：移除原生图传 `<select>`，并在安卓端将其他选项改为纯 DOM 浮层选择器，彻底解决 Chromium WebXR `dom-overlay` 弹出系统菜单后页面无响应的问题。
- **端口冲突自动避让（默认开启）**：优先使用默认端口 `9030 / 9031 / 9032` 保持手机收藏稳定；若端口被占用，自动分配空闲端口并在 TD 状态栏与桌面连接页明确提示，无需手动逐个修改。
- **免手输配对体验（双方案）**：
  - **扫码自动配对**：电脑端二维码自动携带一次性局域网配对码，手机扫码打开后自动完成配对并抹除地址栏参数；
  - **私有局域网免密直连**：TD 第 2 步新增 **「需要配对码（公共网推荐）」** 开关（默认开启），在家/工作室私密 Wi-Fi 关闭后，手机浏览器与 **Needle Go** 均可直接秒连。
- **iOS「此连接非私人连接」刷新提醒**：在设置页与桌面连接页明确提醒——若跳过 CA 证书直接点「访问网站」后卡在加载，手动点一下 Safari 底部刷新按钮 `↻` 即可进入。
- **全新品牌视觉与手柄配色**：TD 插件节点保留 4:3 玻璃拟态视觉封面，桌面连接页与手机图标升级为全新 `TD VCam` 极简图标；全屏手柄去除蓝橙撞色，统一为 **深灰钛金 + 冷钴蓝** 硬件风格。
- **延续 v0.5.x 核心特性**：TD 原生 COMP / TOP 拖拽槽、连接中热切换节点不断线、双端 **回到原点** 一键复位机位、安卓 WebXR 轻量帧缓冲与 60 Hz 同步、全版本 TD（含 Non-Commercial）零报错轻量化加载（~1.28 MB）。

---

## 三步快速上手 · Quick Start

### 中文步骤
1. **下载与拖入节点**：前往 [Releases](https://github.com/shuyang979/TD_VCam/releases/latest) 下载并解压 `TD_VCam.zip`，将 `TD_VCam.tox` 拖入 TouchDesigner。
2. **第 1 步 · 拖入场景节点**：把你的 Camera COMP 拖入 **相机 COMP（拖入）**，把最终渲染 TOP 拖入 **最终画面 TOP（拖入）**。
   - 两个都留空时自动使用内置演示场景；只拖入相机 COMP 也可配合 **全屏手柄模式** 看着电脑屏幕运镜。
   - 连接后随时可更换相机或画面节点，**不会断开手机**；运镜迷路时可随时点 **相机回到原点** 或手机端 **回原点** 复位。
3. **第 2 步 · 启动并扫码**：保持手机与电脑在同一 Wi-Fi、TD 时间线播放，点 **启动 / 打开连接页** 并用手机扫码。
   - 扫码自动携带一次性配对码，打开即连（若在私密 Wi-Fi 下希望 Needle Go 也免输，可关闭第 2 步的「需要配对码」）。
   - 首次连接建议按页面提示安装并完全信任本机 CA 证书；摆好手机点 **设起点并跟随** 即可开拍，或点顶部手柄图标进入 **全屏触控手柄模式**。

### English Steps
1. **Download & Load**: Download and unzip `TD_VCam.zip` from [Releases](https://github.com/shuyang979/TD_VCam/releases/latest), then drag `TD_VCam.tox` into TouchDesigner.
2. **Step 1 · Drag Scene Nodes**: Drag your Camera COMP and final output TOP into the slots (leave both empty for the built-in demo, or drag only a Camera COMP for Fullscreen Gamepad control). You can hot-swap nodes live without disconnecting, and click **Return Camera to Origin** (or tap **Home** on your phone) anytime to reset framing.
3. **Step 2 · Start & Scan**: Keep phone and computer on the same Wi-Fi with TD timeline playing, click **Start / Open Connection**, and scan the QR code (port conflicts are auto-avoided, and QR codes auto-pair with zero typing). Install & trust the local CA certificate on first use, then tap **Set Origin & Follow** or switch to **Fullscreen Gamepad Mode**.

---

## 控制模式与设备支持 · Modes & Compatibility

| 模式 / Mode | 支持设备 / Devices | 说明 / Notes |
| --- | --- | --- |
| **全屏触控手柄（无预览）**<br/>Fullscreen Gamepad | 所有 iPhone &amp; 安卓手机<br/>All iPhones &amp; Android | 钛金钴蓝对称双 360° 摇杆 + L1/L2/R1/R2 肩键 + 回原点 + 变焦/倍率；自动暂停手机预览，低延迟零发热 |
| **手机方向 + 触控移动**<br/>Gyro + Touch | 所有支持陀螺仪的 iPhone &amp; 安卓<br/>iPhone &amp; Android w/ Gyro | 手机陀螺仪控制转动，配合左摇杆 / 触控移动（需可信 HTTPS） |
| **WebXR 空间追踪（实验）**<br/>WebXR 6DoF Tracking | iPhone (ARKit, iOS 18+, 经 Needle Go，**不要求激光雷达**)<br/>Android (Chrome + ARCore + 信任 CA 证书) | 手机真实位移与转动驱动虚拟相机（60 Hz 同步 + 轻量帧缓冲 + 纯 DOM 选择器防卡死）；无 ARCore/GMS 的国行安卓或旧版 iOS 请使用上方两种模式 |

---

## 常见问题 · Troubleshooting

- **iPhone 提示「此连接非私人连接」点「访问网站」后一直卡在空白/加载？**
  这是 iOS Safari 对未信任自签名证书的已知行为：点击「访问网站」后，**手动点一下 Safari 地址栏右下角的刷新按钮 `↻`** 即可加载进入。强烈建议按设置页步骤安装并开启「完全信任」本机 CA 证书，一劳永逸消除弹窗。
- **默认端口 9030 / 9031 / 9032 被占用怎么办？**
  `Ports / 端口` 页默认开启 **端口冲突自动避让**，启动时会自动顺延寻找空闲端口并更新二维码与地址，无需手动逐个修改。
- **在自己家或工作室 Wi-Fi 嫌输配对码麻烦？**
  直接扫电脑连接页二维码会自动配对无需输入；如果还希望在 **Needle Go** 中也完全免输，只需在 TD 参数面板第 2 步关闭 **「需要配对码（公共网推荐）」** 即可（公共/展会网络建议保持开启）。
- **安卓机开启实验空间追踪只有 20–30 帧，或者无法开启？**
  v0.6.0 已启用轻量 XR 帧缓冲与 60 Hz 控制同步，但部分安卓机型的 ARCore 硬件相机本身锁定 30 fps（可停止手机取景或切换「流畅 640」减负）。未安装 Google Play Services for AR（ARCore）的国行机型无法启用 WebXR AR，推荐直接使用 **全屏触控手柄** 或 **手机方向 + 触控移动**。

---

## 作者与授权 · Author & Licensing

<p>
  <img src="docs/images/icon.png" alt="TD VCam Icon" width="28" align="absmiddle" />
  &nbsp;插件制作 / Created by <strong>@会到奇迹山E-Mons</strong> · <a href="https://e-mons.com/">E-Mons.com</a>
</p>

TD VCam 可免费下载。如需转载、再分发或咨询商用授权，请联系作者。  
TD VCam is free to download. Contact the author about redistribution or commercial licensing.

第三方许可 / Third-party notice · [python-qrcode](LICENSE-qrcode.txt)
