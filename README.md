<p align="center">
  <img src="docs/images/cover.png" alt="TD VCam Cover" width="540">
</p>

<h1 align="center">TD VCam</h1>

<p align="center">
  <strong>用 iPhone / iPad / 安卓手机无线控制 TouchDesigner 3D 虚拟相机 · TD 当前屏高清弹窗 · 真原点与自定义机位点 · 8 套全局主题</strong><br>
  <em>Wireless iPhone, iPad &amp; Android Virtual Camera for TouchDesigner — Crisp Built-In TD Window on Active Monitor, True (0,0,0) Origin + Save/Return Camera Mark, 8 Global Themes (Minimal Dark by default), Dedicated iPad Adaptation.</em>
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

## ✨ v0.13.6 · 扫码连接与极简暗色

[下载 TD_VCam.zip](https://github.com/shuyang979/TD_VCam/releases/latest/download/TD_VCam.zip) · [更新记录](https://github.com/shuyang979/TD_VCam/releases/tag/v0.13.6) · [非商业免费，商用须另行授权](LICENSE-TD_VCam.txt)

- **新组件默认免配对码**。只在可信局域网使用。共享网络建议先开启「需要配对码」，扫码后在手机手动输入电脑显示的 4 个小写字母。二维码不含配对码。开启后会断开原免码设备，请先结束录制。
- **默认主题改为极简暗色**。切换主题时，网页四边、横屏安全区和浏览器颜色提示同步更新。系统状态栏和地址栏的实际颜色由浏览器决定。
- **从旧版升级**。保存运镜并停止旧组件，拖入新版 `TD_VCam.tox`，重新指定相机与 TOP，关闭旧标签页再扫码。旧版自动保存的「复古掌机」偏好会一次性切到暗色，其他已保存的主题保持不变。重新选择后会记住你的设置。

New components connect without a code on a trusted LAN. Enable **Require Pairing Code** on shared networks and enter the four letters shown on the computer. **Minimal Dark** is the new default. Page edges follow the selected theme.

## 手机陀螺仪控台 · Gyro controls

选中 **手机陀螺仪 + 左摇杆**，直接打开全屏控台。在顶部切换模式或在「镜头与运动 → 控制方式」中选择，都会进入同一界面。

<p align="center">
  <img src="docs/images/gyro-v0135.png" width="852" alt="陀螺仪控台，左侧摇杆，中间开始跟随，右侧离合和地平线锁定"><br>
  <sub>手机横屏 · 极简暗色 · 浏览器模拟画面</sub>
</p>

1. 点中间的 **开始跟随**。如果浏览器请求访问方向传感器，请按系统提示操作。
2. 用左摇杆移动相机，转动手机调整镜头朝向。需要换握姿时按住右侧 **离合**，调整好再松开。
3. 点左上角 **预览** 返回取景。需要停下相机时，先点 **暂停跟随**。本页重连会保留手动返回的预览状态。

**Gyro + Left Stick** opens the full-screen controls. Tap **Start Follow**, move with the left stick and aim by rotating your phone. Hold **Clutch** to reposition your hands. Tap **Preview** to go back.

- 修复小屏竖屏的离合与焦距重叠、横屏工具栏遮挡及英文标签溢出，调整 iPad 横竖屏布局。
- 只提供 TOP 时保留取景，解绑相机后停止对旧相机的控制。修复非整数倍灵敏度下的转向突跳及长按离合意外暂停。
- 录制保存失败后可重试，停止服务时同步完成保存。连接页新增「断开设备」与「录屏保护」。
- 已使用 TouchDesigner 2025.33230 测试组件。手机与 iPad 界面在 Chrome 模拟触屏环境中验证，涵盖 43 种视口和方向组合。系统授权和无线图传体验取决于实际设备与网络。

<details>
<summary>查看历史版本亮点（v0.13.0 至 v0.10.0）</summary>

### v0.13.0

- **🛡️ TD 内置连接页升级（默认隐藏局域网地址 + 相机直扫提示 + 修复网络选择乱码）**：
  - **修复网络下拉框乱码**：将「连接设置与故障排查 → 当前电脑网络」由易在 TouchDesigner `webrenderTOP` 下产生花屏错位的原生 `<select>` 下拉框替换为纯 HTML 网卡单选卡片，点击即切、零乱码。
  - **默认隐藏局域网地址**：打开 TD 连接页时默认隐藏局域网 URL 保护录屏隐私，随时点「显示地址」展开。
  - **明确系统相机扫码提示**：二维码卡片醒目提示使用 iPhone / 安卓**系统自带「相机」**直接对准扫描（勿用微信 / 支付宝扫一扫）。
- **📐 Needle Go & 横屏手机超大取景框（高度大幅提升）**：
  - 回收 Needle Go 顶部浪费整行宽度的 60px 大空白区——仅右侧参数栏向下避让右上角 Needle Go 原生 `…` 按钮，左侧取景区域直顶屏幕上方。
  - 将横屏底栏优化为单行连接状态 + 单行四键操作坞（`开始/暂停跟随` + `回原点` + `存机位` + `回机位`），状态标签收纳进顶部追踪条，iPhone 横屏预览框高度增至 **`~250px`**（较此前在 Needle Go 内提升近 80%！）。
  - 同步完成 **6 大尺寸全适配验证**（iPhone 横/竖屏、iPhone Pro 窄横屏 `664×393`、小屏安卓 `600×360`、iPad 横/竖屏），全尺寸 0 像素溢出与裁切。

- **v0.12.0**：修复 Needle Go 配对按键不灵敏与摇杆滑出松手卡死、全新影院级「全屏预览」悬浮控台（顶部标明「全屏预览」）、新增隐藏浏览器边框引导、去除重复顶部横幅并消除预览框柔化白边、升级 iOS Safari 切主题双帧重绘。
- **v0.11.0**：修复 WebXR ↔ 全屏手柄互切后预览卡死 `Another signal is connected`、合并「启动追踪 + 开始跟随」为单键开关、精简 TD 面板重复机位按钮、修复最小化 TD 连接窗口后一键弹回前台。
- **v0.10.0**：TD 当前屏幕 1:1 Native HiDPI 连接窗口 + 左下角外链直达个人主页；真原点 `(0,0,0)` + 自由「存机位 / 回机位」；全新红白金「红白机」主题；完整 iPad 横竖屏专属适配。

</details>

---

## 🖥️ TD 当前屏高清连接窗口 & 先连后控流程

<table>
  <tr>
    <td width="52%" align="center">
      <img src="docs/images/dashboard.png" alt="TD Built-In High-DPI Connection Window with Default Hidden IP and Camera Scan Hint" width="100%"><br>
      <sub><b>TD 内置高清连接窗口（默认隐藏地址）</b> · 系统相机直扫提示、纯 HTML 网卡切换零乱码、左下角外链直达个人网站</sub>
    </td>
    <td width="48%" align="center">
      <img src="docs/images/v13-max-preview.png" alt="Enlarged Live Viewfinder in Landscape & Needle Go" width="100%"><br>
      <sub><b>超大取景预览布局</b> · 回收顶部空白 + 单行四键操作坞，iPhone / Needle Go 预览高度大幅提升</sub>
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
      <img src="docs/images/theme-retro.png" alt="Retro Handheld DMG" width="100%"><br>
      <sub><b>1. 复古掌机</b>（经典 DMG 暖灰外壳、橄榄点阵屏与绛红 A/B 键）</sub>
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
      <img src="docs/images/theme-minimal-dark.png" alt="Minimal Dark (Default)" width="100%"><br>
      <sub><b>6. 极简暗色 · 默认</b>（纯粹暗黑单色与极细描边，专注拍摄零干扰）</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/images/theme-minimal-light.png" alt="Minimal Light" width="100%"><br>
      <sub><b>7. 极简浅色</b>（画廊纯白简约美学，明亮日光环境清晰易读）</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/images/theme-nature.png" alt="Forest Moss" width="100%"><br>
      <sub><b>8. 森野清风</b>（松绿林木、亚麻纸感与温暖雪松木色点缀）</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/images/v12-cinema-preview.png" alt="Redesigned Cinema Fullscreen Preview HUD" width="100%"><br>
      <sub><b>全新影院级「全屏预览」悬浮控台</b> · 上下分离毛玻璃 HUD、零重叠、自动避让 Needle Go 菜单</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/images/v12-soft-enlarged-main.png" alt="Enlarged Crisp Viewfinder & Explicit Full Preview Pill" width="100%"><br>
      <sub><b>增大取景框 + 明确区分「全屏手柄 / 全屏预览」</b> · 去除重复顶条与预览框柔化白边</sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="50%" align="center">
      <img src="docs/images/v11-unified-main.png" alt="Unified One-Tap Follow & Retro Handheld Main UI" width="100%"><br>
      <sub><b>单键「开始/暂停跟随」+ 回原点（复古掌机）</b> · 去除冗余追踪键，WebXR ↔ 手柄互切自动恢复取景</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/images/v11-minimal-dark-main.png" alt="Minimal Dark Main UI" width="100%"><br>
      <sub><b>极简暗色主界面</b> · 网页边缘与主题同步，浏览器工具栏颜色取决于系统支持</sub>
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

- **怎么在电脑上隐藏配对信息？**
  - 打开连接页的「录屏保护」，同时隐藏二维码、配对码、网卡地址和 TD 手机地址参数。使用系统相机扫码前先关闭录屏保护。
- **想录屏时完全隐藏顶部地址栏与 IP 胶囊怎么办？**
  - **iPhone / iPad Safari**：点地址栏左侧 `≡` →「隐藏工具栏」，并在 `设置 → Safari → 关闭「显示横向标签页栏」`；若想彻底去掉顶部 IP 胶囊实现 0 顶栏 + 0 状态栏真全屏，可在高级排查中信任本机证书后点 Safari 分享 → **「添加到主屏幕」**，从桌面图标启动。
  - **安卓 Chrome**：进入手柄时会尝试请求浏览器全屏。是否隐藏地址栏和状态栏取决于系统与浏览器设置。

---

## 🚀 快速上手 · Quick Start

1. 前往 [Latest Release](https://github.com/shuyang979/TD_VCam/releases/latest) 下载 `TD_VCam.zip` 解压得到 `TD_VCam.tox`，拖入 TouchDesigner（支持 **2023 / 2025+** 与 Non-Commercial）。
2. **拖入场景节点**。指定 `Camera COMP` 与最终渲染 `TOP`。只拖相机可使用手柄，只拖 TOP 可预览，两项留空可试用内置演示。相机应使用 SRT / XYZ 和单位缩放。插件会将兼容相机的 Pivot 归零并补偿平移。
3. **启动连接服务**。手机与电脑连接同一个可信局域网，保持 TD 时间线播放，点击 **「启动 / 打开连接页」**。
4. **扫码连接**。用手机或 iPad 的系统相机扫码。默认免码。开启「需要配对码」后，在手机上手动输入电脑显示的 4 个小写字母。选择控制方式，点「开始跟随」接手相机。

---

## 使用许可 · License

本版插件采用 [TD VCam 非商业使用许可 1.0](LICENSE-TD_VCam.txt)。非商业项目免费，商用须事先取得作者书面授权。请保留原有署名。禁止冒名、换壳或擅自分发原版和修改版。分享插件请使用[官方下载链接](https://github.com/shuyang979/TD_VCam/releases/latest)。

在社交媒体发布插件教程、演示、测评、操作录屏或介绍工作流程时，请在每条内容的正文、简介、字幕或片尾至少一处注明作者。

> TD VCam 插件制作：@会到奇迹山E-Mons

只发布成片，且没有展示或讲解插件时，无需额外署名。署名不能替代商业授权。

Free for noncommercial projects. Get prior written permission for commercial use. Keep all credits. No rebranding or unauthorized redistribution of original or modified copies. Credit **TD VCam by @会到奇迹山E-Mons** in each social post featuring the plugin or its workflow. Finished footage alone needs no public credit. [Full license](LICENSE-TD_VCam.txt) · [Contact](https://e-mons.com/)

## 👤 联系作者 · Contact

<p>
  <img src="docs/images/icon.png" alt="TD VCam Icon" width="44" align="left" style="margin-right: 12px;">
  插件制作 / Created by <strong>@会到奇迹山E-Mons</strong> · <a href="https://e-mons.com/">E-Mons.com</a><br>
  联系作者 / Contact: <a href="mailto:shuyangwu979@gmail.com">shuyangwu979@gmail.com</a> · 第三方开源许可 / Third-party license: <code>python-qrcode</code>
</p>
