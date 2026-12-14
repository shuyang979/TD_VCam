<p align="center">
  <img src="docs/images/tdvcam-cover.png" alt="TD VCam Cover" width="540">
</p>

<h1 align="center">TD VCam</h1>

<p align="center">
  <strong>用 iPhone / iPad / 安卓手机无线控制 TouchDesigner 3D 虚拟相机 · TD 当前屏高清弹窗 · 真原点与自定义机位点 · 8 套全局主题</strong><br>
  <em>Wireless iPhone, iPad &amp; Android Virtual Camera for TouchDesigner — Crisp Built-In TD Window on Active Monitor, True (0,0,0) Origin + Save/Return Camera Mark, 8 Global Themes (Default: Retro Handheld + Classic Red-White-Gold Famicom), Dedicated iPad Adaptation.</em>
</p>

<p align="center">
  <a href="https://github.com/shuyang979/TD_VCam/releases/latest">
    <img src="https://img.shields.io/github/v/release/shuyang979/TD_VCam?label=Latest%20Release&color=9e1b2a&style=for-the-badge" alt="Latest Release">
  </a>
  <img src="https://img.shields.io/badge/TouchDesigner-2023%20%2F%202025+-1d4ed8?style=for-the-badge" alt="TouchDesigner">
  <img src="https://img.shields.io/badge/iPhone%20%7C%20iPad%20%7C%20Android-Zero%20App%20Required-10b981?style=for-the-badge" alt="iPhone iPad Android">
  <img src="https://img.shields.io/badge/Global%20Themes-8%20Styles-8c1d40?style=for-the-badge" alt="8 Global Themes">
</p>

---

## ✨ `v0.10.0` 核心亮点 · What’s New

- **🖥️ TD 内置连接窗口体验全面修复**：
  - **在当前屏幕弹出**：启用 `Shift to Single Display = Keep on Display with Cursor`，点击「启动 / 打开连接页」直接在鼠标与插件所在的当前显示器居中弹出，不再跑去副屏。
  - **1:1 原生高清锐利显示**：关闭模糊的操作系统拉伸（`DPI Scaling = Native`），并自动匹配当前授权与显示器 DPI（Commercial/Pro 支持高达 2K/4K Retina 清晰度，Non-Commercial 自动锁定 1280px 无损上限）。
  - **外部浏览器打开个人主页 & 录屏隐私开关**：点击左下角 `E-Mons.com ↗` 直接拉起系统浏览器访问个人网站；二维码下方新增「隐藏地址」一键开关，方便录屏教程时隐去局域网地址文字。
- **📍 真原点 `(0,0,0)` + 全新「存机位 / 回机位」（含位置与角度）**：
  - **回原点**：真正将相机的 `tx / ty / tz / rx / ry / rz` 归零到世界原点 `(0, 0, 0)`。
  - **存机位 / 回机位**：运镜到满意构图后点一次 **「存机位」** 记录当前精确位置与角度；之后自由游走随时一键 **「回机位」** 秒回刚才的机位（手机主界面、全屏取景、全屏手柄与 TD 参数面板四处同步可用）。
- **🎮 「格斗街机」焕新为经典红白金「红白机」主题**：暖象牙白机身、深红按键与香槟金金属拉丝面板，与默认「复古掌机 DMG」、Win98 复古视窗、SFC 经典主机、云朵软糖、极简纯黑/纯白、森野清风共同构成 8 套全局主题。
- **📱 完整 iPad 横竖屏专属适配 & Safari 隐藏工具栏间距修复**：
  - 新增 `.tablet-ui` 平板响应式引擎：iPad 横屏采用下沉人体工学双摇杆握持区，iPad 竖屏采用「上方大屏取景 + 下方完整参数坞」布局（无需反复开关抽屉）。
  - 修复 iPhone Safari 开启「隐藏工具栏」后的顶底贴边问题，并改进 `<meta name="theme-color">` 刷新机制使系统栏配色紧跟当前主题；同时在底部状态栏隐去 `127.0.0.1` 显示为 `TouchDesigner · 已回执`。

---

## 🖥️ TD 当前屏高清连接窗口 & 先连后控流程

<table>
  <tr>
    <td width="52%" align="center">
      <img src="docs/images/dashboard.png" alt="TD Built-In High-DPI Connection Window with Hide IP Toggle" width="100%"><br>
      <sub><b>TD 内置高清连接窗口</b> · 当前屏幕居中弹出、左下角外链直达个人网站、支持「隐藏地址」录屏隐私</sub>
    </td>
    <td width="48%" align="center">
      <img src="docs/images/connect-first.png" alt="Connect-First Gate (Default Retro Handheld Theme)" width="100%"><br>
      <sub><b>默认「复古掌机」全局主题 & 先连 TD 锁定态</b> · 未连接前锁定操作，配对后自动解锁</sub>
    </td>
  </tr>
</table>

---

## 📱 iPad 横竖屏专属适配（导播级控台布局）

<table>
  <tr>
    <td width="38%" align="center">
      <img src="docs/images/ipad-landscape-main.png" alt="iPad Landscape Main UI" width="100%"><br>
      <sub><b>iPad 横屏主界面</b> · 宽屏实时监看 + 完整参数侧栏 + 存机位/回机位</sub>
    </td>
    <td width="38%" align="center">
      <img src="docs/images/ipad-landscape-gp.png" alt="iPad Landscape Gamepad" width="100%"><br>
      <sub><b>iPad 横屏全屏手柄</b> · 双摇杆下沉贴合双手拇指握持区</sub>
    </td>
    <td width="24%" align="center">
      <img src="docs/images/ipad-portrait-gp.png" alt="iPad Portrait Gamepad" width="100%"><br>
      <sub><b>iPad 竖屏全屏手柄</b> · 上控台 + 下对称大摇杆</sub>
    </td>
  </tr>
</table>

---

## 🎨 全局 8 套主题风格（主界面 + 弹窗 + 全屏手柄 + Needle Go 同步生效）

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/images/theme-retro.png" alt="Retro Handheld DMG (Default)" width="100%"><br>
      <sub><b>1. 复古掌机 · 默认</b>（经典 DMG 暖灰外壳、橄榄点阵屏与绛红 A/B 键）</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/images/theme-famicom.png" alt="Famicom Retro Red-White-Gold" width="100%"><br>
      <sub><b>2. 红白机 · 全新</b>（经典红白机身、香槟金金属面板、回原点/存机位/回机位三连键）</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/images/theme-win98.png" alt="Win98 Classic Desktop" width="100%"><br>
      <sub><b>3. 复古视窗</b>（Windows 98 青绿桌面、渐变蓝标题栏与 3D 立体控件）</sub>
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

<table>
  <tr>
    <td width="33%" align="center">
      <img src="docs/images/theme-famicom-main.png" alt="Famicom Main UI" width="100%"><br>
      <sub><b>红白机主界面</b> · 手机横屏安全间距优化</sub>
    </td>
    <td width="33%" align="center">
      <img src="docs/images/theme-win98-main.png" alt="Win98 Main UI" width="100%"><br>
      <sub><b>复古视窗（Win98）主界面</b></sub>
    </td>
    <td width="33%" align="center">
      <img src="docs/images/theme-soft-main.png" alt="Soft Cloud Main UI" width="100%"><br>
      <sub><b>云朵软糖主界面</b></sub>
    </td>
  </tr>
</table>

---

## 🔒 录屏 IP 隐私说明 & 隐藏浏览器顶栏指南

- **顶部出现 `192.168.x.x` 会泄露隐私吗？**
  - **不会。** `192.168.x.x`、`10.x.x.x`、`172.16–31.x.x` 属于 RFC 1918 局域网私有地址，只在你自己的 Wi-Fi 路由器内部有效，发视频到网上**既不会泄露公网 IP 或地理位置，外网也无法访问你的电脑**。
- **想录屏时完全隐藏顶部地址栏与 IP 胶囊怎么办？**
  - **iPhone / iPad Safari**：点地址栏左侧 `≡` →「隐藏工具栏」，并在 `设置 → Safari → 关闭「显示横向标签页栏」`；若想彻底去掉顶部 IP 胶囊实现 0 顶栏 + 0 状态栏真全屏，可在高级排查中信任本机证书后点 Safari 分享 → **「添加到主屏幕」**，从桌面图标启动。
  - **安卓 Chrome**：进入全屏手柄会自动进入原生真全屏（地址栏与状态栏全隐藏）。

---

## 🚀 快速上手 · Quick Start

1. 前往 [Latest Release](https://github.com/shuyang979/TD_VCam/releases/latest) 下载 `TD_VCam.zip` 解压得到 `TD_VCam.tox`，拖入 TouchDesigner（支持 **2023 / 2025+** 与 Non-Commercial）。
2. **第 1 步 · 拖入场景节点**：拖入你的 `Camera COMP` 与最终渲染 `TOP`（留空则自动用内置演示；非零 `Pivot` 会自动无损归零）。可随时使用 **回原点 `(0,0,0)`**、**存机位** 与 **回机位**。
3. **第 2 步 · 启动连接服务**：确保同 Wi-Fi 且时间线播放，点击 **「启动 / 打开连接页」** 即在当前屏幕高清弹出连接窗口（也可在 `Ports / 端口` 页关闭内置窗口切回外部浏览器）。
4. **第 3 步 · 扫码连接开拍**：手机或 iPad 扫码免装证书直连，先连接 TouchDesigner 后自动解锁全屏手柄、实时取景、8 套全局主题与全部镜头参数。

---

## 👤 作者与授权 · Author & Licensing

<p>
  <img src="docs/images/icon.png" alt="TD VCam Icon" width="44" align="left" style="margin-right: 12px;">
  插件制作 / Created by <strong>@会到奇迹山E-Mons</strong> · <a href="https://e-mons.com/">E-Mons.com</a><br>
  联系作者 / Contact: <a href="mailto:shuyangwu979@gmail.com">shuyangwu979@gmail.com</a> · 第三方开源许可 / Third-party license: <code>python-qrcode</code>
</p>
