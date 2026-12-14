<div align="center">

<img src="docs/images/cover.png" alt="TD VCam Cover" width="760" />

<h1>TD VCam</h1>

<p>
  <strong>用 iPhone 或安卓手机无线控制 TouchDesigner 3D 虚拟相机</strong><br/>
  <sub>Wireless Mobile Virtual Camera Controller for TouchDesigner · iPhone &amp; Android</sub>
</p>

<p>
  <a href="https://github.com/shuyang979/TD_VCam/releases/latest">
    <img src="https://img.shields.io/badge/Release-v0.8.0-2563eb?style=flat-square" alt="v0.8.0" />
  </a>
  <img src="https://img.shields.io/badge/TouchDesigner-2025%2B-0f172a?style=flat-square" alt="TouchDesigner 2025+" />
  <img src="https://img.shields.io/badge/Gamepad%20Skins-8%20Themes-d90429?style=flat-square" alt="8 Gamepad Skins" />
  <img src="https://img.shields.io/badge/Direct%20QR-No%20Cert%20Install-059669?style=flat-square" alt="Direct QR No Cert Install" />
</p>

</div>

---

## 界面预览 · Visual Showcase

### 1. 触控即全屏 · 8 套硬件主题皮肤（全面适配 iPhone Pro / SE 与小屏安卓）
> 选择触控模式直接全屏开拍，内置 **8 套精致硬件皮肤**——重点重做 **街霸 / 拳皇 Sanwa JLF 3D 红球头格斗摇杆台**，以及钛金钴蓝、极地白银、暗室徕卡、夜视碧绿、复古掌机、赛博紫霓、赛道碳纤；全量采用逻辑视口响应式缩放，全面适配 `568×320`、`600×360`、`664×393`（iPhone Pro Safari）、`360×640` 等各类小屏机型横竖屏。

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/images/skin-arcade.png" alt="Street Fighter / KOF Fightstick Red Ball-Top" width="100%" /><br/>
      <sub><b>格斗街机 · 街霸/拳皇 Sanwa 红球头摇杆台</b> · Fightstick</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/images/skin-titanium.png" alt="Titanium Cobalt Skin" width="100%" /><br/>
      <sub><b>钛金钴蓝（默认）</b> · Titanium Cobalt</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/images/skin-retro.png" alt="Retro DMG Handheld Skin" width="100%" /><br/>
      <sub><b>复古掌机 · 经典暖灰 DMG</b> · Retro Handheld</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/images/skin-carbon.png" alt="Motorsport Carbon F1 Skin" width="100%" /><br/>
      <sub><b>赛道碳纤 · F1 红黑碳纤维</b> · Motorsport Carbon</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/images/skin-vapor.png" alt="Cyber Violet Skin" width="100%" /><br/>
      <sub><b>赛博紫霓 · 暗夜紫晶</b> · Cyber Violet</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/images/skin-glacier.png" alt="Glacier Studio Light Skin" width="100%" /><br/>
      <sub><b>极地白银 · 日间浅色</b> · Glacier Studio</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/images/skin-tactical.png" alt="Tactical Emerald Skin" width="100%" /><br/>
      <sub><b>夜视碧绿 · 光学刻度</b> · Tactical Night</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/images/skin-cine.png" alt="Cinema Matte Monochrome Skin" width="100%" /><br/>
      <sub><b>暗室徕卡 · 极简黑白</b> · Cinema Matte</sub>
    </td>
  </tr>
</table>

### 2. 扫码直连开拍（无需下载安装任何证书）
> 电脑连接页二维码直连拍摄页并自动携带一次性局域网配对码；手机扫码后在浏览器提示点「访问网站 / 继续前往」（iPhone 点一下右下角刷新 `↻`）即可立即使用全屏手柄、三轴云台陀螺仪与实时 WebRTC 图传，零证书下载焦虑。

<div align="center">
  <img src="docs/images/dashboard.png" alt="Direct QR Desktop Connection Dashboard" width="820" />
</div>

### 3. 三轴云台陀螺仪控台 & 小屏竖屏适配
> 「手机陀螺仪 + 左摇杆」模式配备 **实时人工地平线**、**地平线锁定（防歪斜）**、**0.5×–2× 灵敏度** 与右手 **「按住离合」垫**；小屏安卓 / iPhone SE 竖屏同样布局紧凑无裁切。

<table>
  <tr>
    <td width="64%" align="center">
      <img src="docs/images/gyro-deck.png" alt="3-Axis Horizon-Lock Gyro + Clutch Deck" width="100%" /><br/>
      <sub><b>三轴云台陀螺仪控台</b> · Horizon-Lock Gyro &amp; Clutch</sub>
    </td>
    <td width="36%" align="center">
      <img src="docs/images/small-android-portrait.png" alt="Small Android 360x640 Portrait Layout" width="100%" /><br/>
      <sub><b>小屏竖屏实测（360×640）</b> · Small Portrait Fit</sub>
    </td>
  </tr>
</table>

---

## v0.8.0 核心更新 · What’s New

- **彻底修复 iPhone Pro / 数字系列与小屏安卓全屏手柄错位**：修复此前 `width < 720` 将 Safari 横屏（如 iPhone Pro `664×393`）误判为竖屏堆叠及 `vh/vw` 旋转错位问题，全量改用逻辑变量 `--ui-w`/`--ui-h` 与超小屏紧凑布局，全面通过 `568×320`、`600×360`、`664×393`、`360×640`、`375×667`、`844×390` 全尺寸实测。
- **触控模式 = 直接全屏手柄**：移除令人困惑的非全屏触控页与侧栏方向键，选触控模式即直接全屏开拍，一键「开始跟随」立即运镜。
- **自动无损修复 TD 相机 `Pivot ≠ 0` 失效问题**：在 TD 视口旋转不小心改了 `px/py/pz` 时，插件接入相机自动将当前 4×4 机位无损烘焙到 `tx/ty/tz/rx/ry/rz` 并将 Pivot 归零（0.000 mm 构图零偏移），不再因 Pivot 报错导致插件无响应。
- **去掉强制「下载信任证书」引导墙**：桌面连接页二维码改为直连拍摄页，无需下载安装任何证书即可使用全屏手柄、陀螺仪与实时图传；可选本地证书入口仅收纳在最底部折叠的「连接设置与故障排查」中（仅当使用 iPhone Needle Go 遇拦截或想永久消除浏览器提示时才需考虑）。
- **全屏手柄升级至 8 套皮肤 + 重做「格斗街机」**：全新街霸/拳皇风格 Sanwa JLF 3D 高光红球头摇杆、哑光防尘垫片、八角限位盘与红/白亮面微动按键；8 套皮肤涵盖钛金钴蓝、格斗街机、极地白银、暗室徕卡、夜视碧绿、复古掌机、赛博紫霓、赛道碳纤。
- **Needle Go 默认横屏 & 界面主次精简**：Needle Go 进入默认改为横屏（充电口朝右）；主界面顶栏与侧边栏重构出「常用控制 / 进阶与工具」清晰层级，低频设置默认折叠收纳。

---

## 三步快速上手 · Quick Start

### 中文步骤
1. **下载与拖入节点**：前往 [Releases](https://github.com/shuyang979/TD_VCam/releases/latest) 下载并解压 `TD_VCam.zip`，将 `TD_VCam.tox` 拖入 TouchDesigner。
2. **第 1 步 · 拖入场景节点**：把你的 Camera COMP 拖入 **相机 COMP（拖入）**，把最终渲染 TOP 拖入 **最终画面 TOP（拖入）**。
   - 两个都留空时自动使用内置演示场景；只拖入相机 COMP 也可直接用全屏手柄看着电脑屏幕运镜。
   - 若相机因视口旋转不小心改了 `Pivot`，插件会自动无损归零；连接后随时可热切换节点不掉线，迷路可随时点 **回原点**。
3. **第 2 步 · 启动并扫码直连**：保持手机与电脑在同一 Wi-Fi、TD 时间线播放，点 **启动 / 打开连接页** 并用手机扫码。
   - 端口被占用自动避让，扫码自动配对无需手输（无需安装任何证书；首次打开遇浏览器本地提示点「访问网站 + 刷新 `↻`」或「高级 → 继续前往」即可）；在家庭/工作室私密 Wi-Fi 下也可关闭第 2 步「需要配对码」实现 Needle Go 秒连。

### English Steps
1. **Download & Load**: Download and unzip `TD_VCam.zip` from [Releases](https://github.com/shuyang979/TD_VCam/releases/latest), then drag `TD_VCam.tox` into TouchDesigner.
2. **Step 1 · Drag Scene Nodes**: Drag your Camera COMP and final output TOP into the slots (leave both empty for demo; non-zero Camera Pivot values are automatically neutralized without shifting framing). Hot-swap nodes anytime without disconnecting.
3. **Step 2 · Start & Direct QR Scan**: Keep both devices on the same Wi-Fi with TD timeline playing, click **Start / Open Connection**, and scan the direct HTTPS QR code — no certificate download required (port conflicts are auto-avoided and QR codes auto-pair). Touch mode launches directly into the 8-skin Fullscreen Gamepad.

---

## 控制模式与设备支持 · Modes & Compatibility

| 模式 / Mode | 支持设备 / Devices | 说明 / Notes |
| --- | --- | --- |
| **触控手柄（直接全屏 · 8 套皮肤）**<br/>Fullscreen Touch Gamepad | 所有 iPhone &amp; 安卓手机<br/>All iPhones &amp; Android | 选即全屏，8 套硬件皮肤（含街霸/拳皇红摇杆格斗台）；全面适配小屏横竖屏，低延迟零发热 |
| **三轴云台陀螺仪 + 左摇杆**<br/>Horizon-Lock Gyro + Stick | 所有支持陀螺仪的 iPhone &amp; 安卓<br/>iPhone &amp; Android w/ Gyro | 地平线锁定防歪斜 + 0.5×–2× 灵敏度 + 右手「按住离合」垫自由调握姿 |
| **WebXR 空间追踪（实验）**<br/>WebXR 6DoF Tracking | iPhone (ARKit, iOS 18+, 经 Needle Go，**不要求激光雷达**)<br/>Android (Chrome + ARCore) | 默认横屏（充电口朝右），Needle Go 内切其他模式不跳回 Safari；无 ARCore 机型请用上方两种模式 |

---

## 作者与授权 · Author & Licensing

<p>
  <img src="docs/images/icon.png" alt="TD VCam Icon" width="28" align="absmiddle" />
  &nbsp;插件制作 / Created by <strong>@会到奇迹山E-Mons</strong> · <a href="https://e-mons.com/">E-Mons.com</a>
</p>

TD VCam 可免费下载。如需转载、再分发或咨询商用授权，请联系作者。  
TD VCam is free to download. Contact the author about redistribution or commercial licensing.

第三方许可 / Third-party notice · [python-qrcode](LICENSE-qrcode.txt)
