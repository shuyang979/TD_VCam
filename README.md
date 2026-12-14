<p align="center">
  <img src="docs/images/tdvcam-cover.png" alt="TD VCam Cover" width="540">
</p>

<h1 align="center">TD VCam</h1>

<p align="center">
  <strong>用 iPhone / 安卓手机无线控制 TouchDesigner 3D 虚拟相机 · 实时图传 · TD 内置连接窗口 · 全局 8 套主题 · 扫码免证书直连</strong><br>
  <em>Wireless iPhone &amp; Android Virtual Camera for TouchDesigner — Built-In TD Connection Window, Connect-First Workflow, 8 Global Themes (Default: Retro Handheld), Direct QR Scan (No Certificate Needed).</em>
</p>

<p align="center">
  <a href="https://github.com/shuyang979/TD_VCam/releases/latest">
    <img src="https://img.shields.io/github/v/release/shuyang979/TD_VCam?label=Latest%20Release&color=2563eb&style=for-the-badge" alt="Latest Release">
  </a>
  <img src="https://img.shields.io/badge/TouchDesigner-2023%20%2F%202025+-1d4ed8?style=for-the-badge" alt="TouchDesigner">
  <img src="https://img.shields.io/badge/iOS%20%26%20Android-Zero%20App%20Required-10b981?style=for-the-badge" alt="iOS & Android">
  <img src="https://img.shields.io/badge/Global%20Themes-8%20Styles-8c1d40?style=for-the-badge" alt="8 Global Themes">
</p>

---

## ✨ `v0.9.0` 核心亮点 · What’s New

- **🖥️ TouchDesigner 内置弹出连接窗口（免切外部浏览器）**：点击第 2 步「启动 / 打开连接页」直接通过 TD 内置 Web Render 弹出交互窗口（`1040×740`，兼容 Non-Commercial `1280px` 分辨率上限，窗口关闭自动休眠零占用；页脚亦保留「在系统浏览器打开 ↗」与 Ports 页开关）。
- **🔒 先连接 TD、再解锁操作的清晰流程**：未连接 TouchDesigner 前自动锁定全屏手柄、侧栏参数与跟拍控制，中心仅保留清晰的「第 1 步 · 连接 TouchDesigner」主按钮；配对连通后自动解锁并进入触控全屏手柄，断连时也会优雅拦截提示重连。
- **🎨 全局 8 套多样美学主题（默认「复古掌机 DMG」）**：主题全面覆盖主界面、侧栏、弹窗、全屏手柄与 **Needle Go**（跳转 Needle Go 自动携带当前主题，并动态同步系统浏览器栏颜色 `theme-color`），从掌机、Win98 复古桌面、格斗街机、SFC 主机到云朵软糖、极简纯黑/纯白与森野自然一应俱全。
- **📐 全屏去顶栏 / 去状态栏指南与体验优化**：内置一键查看「隐藏浏览器顶栏与状态栏」指引，提供 iPhone Safari 隐藏地址栏/多标签栏、关闭竖屏锁定横握自动隐藏时间状态栏、以及安卓 Chrome / PWA 原生真全屏方案。
- **🔧 延续 `v0.8.0` 底层打磨**：自动无损归零 TD 相机非零 `Pivot`（零画面偏移）、小屏 iPhone Pro / SE 与安卓横竖屏零裁切适配、扫码免装证书直连、港口冲突自动避让与三档画质无断连热切。

---

## 🖥️ TouchDesigner 内置连接窗口 & 先连后控流程

<table>
  <tr>
    <td width="52%" align="center">
      <img src="docs/images/dashboard.png" alt="TouchDesigner Built-In Connection Window" width="100%"><br>
      <sub><b>TD 内置弹出连接窗口</b> · 免切浏览器，单屏呈现场景状态、直连二维码与 4 位配对码</sub>
    </td>
    <td width="48%" align="center">
      <img src="docs/images/connect-first.png" alt="Connect-First Gate (Default Retro Handheld Theme)" width="100%"><br>
      <sub><b>默认「复古掌机」全局主题 & 先连 TD 锁定态</b> · 连接前锁定其他操作，杜绝误点</sub>
    </td>
  </tr>
</table>

---

## 🎨 全局 8 套主题风格（主界面 + 弹窗 + 全屏手柄 + Needle Go 同步生效）

<table>
  <tr>
    <td width="33%" align="center">
      <img src="docs/images/theme-picker.png" alt="Global 8-Theme Picker" width="100%"><br>
      <sub><b>一键全局主题选择器</b> · 8 套风格即时生效并同步 Needle Go</sub>
    </td>
    <td width="33%" align="center">
      <img src="docs/images/theme-win98-main.png" alt="Win98 Main UI" width="100%"><br>
      <sub><b>复古视窗（Win98）主界面</b> · 蓝灰渐变标题栏与经典 3D 浮雕边框</sub>
    </td>
    <td width="33%" align="center">
      <img src="docs/images/theme-soft-main.png" alt="Soft Cloud Main UI" width="100%"><br>
      <sub><b>云朵软糖主界面</b> · 奶油软乎乎圆润卡片与柔和马卡龙色调</sub>
    </td>
  </tr>
</table>

### 全屏双摇杆控台 · 8 套主题实拍

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/images/theme-retro.png" alt="Retro Handheld DMG (Default)" width="100%"><br>
      <sub><b>1. 复古掌机 · 默认</b>（经典 DMG 暖灰外壳、橄榄点阵屏与绛红 A/B 键）</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/images/theme-win98.png" alt="Win98 Classic Desktop" width="100%"><br>
      <sub><b>2. 复古视窗</b>（Windows 98 青绿桌面、渐变蓝标题栏与 3D 立体控件）</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/images/theme-arcade.png" alt="Fightstick Arcade" width="100%"><br>
      <sub><b>3. 格斗街机</b>（街霸 / 拳皇三和 JLF 3D 红球摇杆、八角限位与亮面圆键）</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/images/theme-console.png" alt="Super Console SFC" width="100%"><br>
      <sub><b>4. 经典主机</b>（SFC / SNES 灰银机身与红黄蓝绿四色肩键）</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/images/theme-soft.png" alt="Soft Cloud" width="100%"><br>
      <sub><b>5. 云朵软糖</b>（轻柔软乎乎奶油配色、果冻粉摇杆与蓬松阴影）</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/images/theme-minimal-dark.png" alt="Minimal Dark" width="100%"><br>
      <sub><b>6. 极简纯黑</b>（纯粹暗黑单色与极细描边，专注拍摄零干扰）</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/images/theme-minimal-light.png" alt="Minimal Light" width="100%"><br>
      <sub><b>7. 极简纯白</b>（画廊纯白简约美学，明亮日光环境清晰易读）</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/images/theme-nature.png" alt="Forest Moss" width="100%"><br>
      <sub><b>8. 森野清风</b>（松绿林木、亚麻纸感与温暖雪松木色点缀）</sub>
    </td>
  </tr>
</table>

---

## 📱 全屏去顶栏指南、陀螺仪云台 & 小屏竖屏适配

<table>
  <tr>
    <td width="40%" align="center">
      <img src="docs/images/bar-tip.png" alt="Hide Browser Bars Guide" width="100%"><br>
      <sub><b>内置「全屏去顶栏指南」</b> · iPhone Safari / 状态栏 / 安卓真全屏一步搞定</sub>
    </td>
    <td width="40%" align="center">
      <img src="docs/images/gamepad-gyro.png" alt="Gyro + Left Stick Console" width="100%"><br>
      <sub><b>陀螺仪 + 左摇杆全屏云台</b> · 人工地平线锁定 + 右手离合垫</sub>
    </td>
    <td width="20%" align="center">
      <img src="docs/images/small-android-portrait.png" alt="Small-Screen Portrait Fit" width="100%"><br>
      <sub><b>小屏竖屏适配</b></sub>
    </td>
  </tr>
</table>

### 隐藏手机浏览器顶栏 & 状态栏小贴士
- **iPhone Safari 横屏去掉顶部地址栏与多标签栏**：点击地址栏左侧的 **`≡`**（或旧版 `大小`）→ 点 **「隐藏工具栏」** 即可立刻收起顶栏；想永久隐藏第二行横向标签栏，在 iPhone 打开 **`设置 → App → Safari 浏览器 → 关闭「显示横向标签页栏」`**。
- **iPhone 去掉左侧时间与电量状态栏**：手机开启「竖屏方向锁定」时，iOS 系统会强制在机身顶部保留时间与灵动岛状态栏。使用触控手柄或陀螺仪模式时，建议在控制中心 **关闭「竖屏方向锁定」并横握手机**——iOS 横屏下会自动隐藏系统时间状态栏；如需 0 顶栏 + 0 状态栏的真全屏体验，可在高级排查中信任本机证书后点 Safari 分享 → **「添加到主屏幕」** 启动。
- **安卓 Chrome**：进入全屏手柄会自动调用原生真全屏（自动隐藏地址栏与系统状态栏），也可点右上角菜单 →「添加到主屏幕」。

---

## 🚀 快速上手 · Quick Start

### 1. 下载插件
前往 [Latest Release](https://github.com/shuyang979/TD_VCam/releases/latest) 下载 `TD_VCam.zip` 并解压得到 `TD_VCam.tox`。

### 2. 在 TouchDesigner 中接入（按参数面板顺序 1 → 2 → 3）
1. 将 `TD_VCam.tox` 拖入 TouchDesigner 工程（支持 **2023 / 2025+** 与 Non-Commercial）。
2. **第 1 步 · 拖入场景节点**：
   - 将你的 `Camera COMP` 拖入 **「相机 COMP（拖入）」**（若相机在视口旋转被不小心改了 `Pivot`，插件会自动无损归零且不偏移当前构图）。
   - 将你的最终渲染 `TOP` 拖入 **「最终画面 TOP（拖入）」**。
   - *留空两者则自动启用内置 3D 演示场景；也可只拖相机 COMP 配合全屏手柄零延迟操控。*
3. **第 2 步 · 启动连接服务**：
   - 确保手机与电脑连接同一 Wi-Fi 且 TD 时间线正在播放。
   - 点击 **「启动 / 打开连接页」** —— 直接在 TouchDesigner 内弹出连接窗口（可在 `Ports / 端口` 页关闭「TD 内置窗口打开连接页」切回外部浏览器）。
   - 默认开启 **「端口冲突自动避让」**；内网自用可关闭 **「需要配对码」** 体验零输入直连。
4. **第 3 步 · 手机扫码先连接，即刻开拍**：
   - 手机扫码直达拍摄页（**无需下载安装任何证书**；首次提示「非私人连接」时，iPhone 点「访问网站」后点一下右下角刷新 `↻`，安卓点「高级 → 继续前往」）。
   - 未连接 TD 前页面会引导先完成连接；连接成功后自动解锁全屏手柄、实时取景、8 套全局主题与全部镜头参数。

---

## 🎮 三种控制模式与兼容性说明

| 控制模式 | 适用设备 | 说明 |
| :--- | :--- | :--- |
| **触控手柄（全屏）** | **所有 iPhone 与安卓手机** | 连接 TD 后自动进入全屏双摇杆控台，内置 8 套全局主题（默认复古掌机），零学习成本、低延迟 60Hz 手感 |
| **手机陀螺仪 + 左摇杆** | **所有 iPhone 与安卓手机** | 三轴地平线防歪斜 + 右手「按住离合」随时调整握姿 + 0.5×–2× 灵敏度调节 |
| **WebXR 空间追踪（实验）** | **iPhone（iOS 18+ 经 Needle Go，不要求激光雷达）**<br>**安卓（Chrome + ARCore）** | 追踪手机真实前后左右移动与旋转；Needle Go 默认横屏、自动继承当前全局主题且切模式不退回 Safari |

---

## 👤 作者与授权 · Author & Licensing

<p>
  <img src="docs/images/icon.png" alt="TD VCam Icon" width="44" align="left" style="margin-right: 12px;">
  插件制作 / Created by <strong>@会到奇迹山E-Mons</strong> · <a href="https://e-mons.com/">E-Mons.com</a><br>
  联系作者 / Contact: <a href="mailto:shuyangwu979@gmail.com">shuyangwu979@gmail.com</a> · 第三方开源许可 / Third-party license: <code>python-qrcode</code>
</p>
