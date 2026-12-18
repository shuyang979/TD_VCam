# Virtual Camera

*Plugin for TouchDesigner* · v0.13.7 · @会到奇迹山E-Mons

Turn your phone to aim a Camera COMP, move with the left stick and watch your final TOP in the browser. Save a camera position or record a move to replay while you adjust lighting and geometry.

手机转向控制 Camera COMP，左摇杆移动，浏览器实时查看最终 TOP。可以保存机位、录制运镜，在调整灯光和场景时重复播放同一段镜头。

**[Download Virtual_Camera.zip · 下载插件](https://github.com/shuyang979/Virtual-Camera/releases/latest/download/Virtual_Camera.zip)**　 [Release notes · 更新记录](https://github.com/shuyang979/Virtual-Camera/releases/tag/v0.13.7)　 [License · 许可](LICENSE-Virtual-Camera.txt)

[Theme gallery · 八套主题](#theme-gallery--八套主题)　 [Quick start · 快速开始](#快速开始)

![Virtual Camera by E-Mons](docs/images/cover.png)

## Phone & tablet · 手机与平板

**Gyro + Left Stick** opens the full-screen controls. The left stick moves the camera. Hold Clutch on the right to reposition your hands without changing the shot. Release to resume aiming.

![Gyro controls on a phone in landscape](docs/images/phone-gyro.png)

**Live preview** shows the final TOP. Open the camera settings to change preview quality, orientation and control mode. Touch Gamepad works without motion sensors. Minimal Dark is the default for new users, with eight themes available.

![Tablet preview with the built-in demo](docs/images/tablet-preview.png)

<details>
<summary>Portrait layouts · 竖屏布局</summary>

<p><img src="docs/images/phone-preview.png" width="29%" alt="Phone preview in portrait"> <img src="docs/images/tablet-gyro.png" width="48%" alt="Tablet gyro controls in portrait"></p>

</details>

Screens shown in simulated phone and tablet viewports with the built-in demo. Timing values are illustrative. 界面图来自浏览器尺寸模拟，取景使用内置演示画面，图中延迟和帧率不代表实机性能。

## Theme gallery · 八套主题

Tap the palette in the top bar to change themes. Compare the same **Gyro + Left Stick** layout below. Select any screenshot for the full-size image.

点顶部调色盘即可切换主题。下面是同一套陀螺仪控台的八种外观，点击图片可查看原图。

| **Minimal Dark · 极简暗色**<br>[![Minimal Dark gyro controls · 极简暗色陀螺仪控台](docs/images/themes/en/minimal-dark.png)](docs/images/themes/en/minimal-dark.png) | **Minimal Light · 极简浅色**<br>[![Minimal Light gyro controls · 极简浅色陀螺仪控台](docs/images/themes/en/minimal-light.png)](docs/images/themes/en/minimal-light.png) |
| :---: | :---: |
| **Soft Cloud · 云朵软糖**<br>[![Soft Cloud gyro controls · 云朵软糖陀螺仪控台](docs/images/themes/en/soft.png)](docs/images/themes/en/soft.png) | **Forest Moss · 森野清风**<br>[![Forest Moss gyro controls · 森野清风陀螺仪控台](docs/images/themes/en/nature.png)](docs/images/themes/en/nature.png) |
| **Retro DMG · 复古掌机**<br>[![Retro DMG gyro controls · 复古掌机陀螺仪控台](docs/images/themes/en/retro.png)](docs/images/themes/en/retro.png) | **Famicom Retro · 红白机**<br>[![Famicom Retro gyro controls · 红白机陀螺仪控台](docs/images/themes/en/famicom.png)](docs/images/themes/en/famicom.png) |
| **Win98 Classic · 复古视窗**<br>[![Win98 Classic gyro controls · 复古视窗陀螺仪控台](docs/images/themes/en/win98.png)](docs/images/themes/en/win98.png) | **Super Console · 经典主机**<br>[![Super Console gyro controls · 经典主机陀螺仪控台](docs/images/themes/en/console.png)](docs/images/themes/en/console.png) |

<details>
<summary>查看全部中文界面截图 · Chinese interface</summary>

| **Minimal Dark · 极简暗色**<br>[![Minimal Dark gyro controls · 极简暗色陀螺仪控台](docs/images/themes/zh/minimal-dark.png)](docs/images/themes/zh/minimal-dark.png) | **Minimal Light · 极简浅色**<br>[![Minimal Light gyro controls · 极简浅色陀螺仪控台](docs/images/themes/zh/minimal-light.png)](docs/images/themes/zh/minimal-light.png) |
| :---: | :---: |
| **Soft Cloud · 云朵软糖**<br>[![Soft Cloud gyro controls · 云朵软糖陀螺仪控台](docs/images/themes/zh/soft.png)](docs/images/themes/zh/soft.png) | **Forest Moss · 森野清风**<br>[![Forest Moss gyro controls · 森野清风陀螺仪控台](docs/images/themes/zh/nature.png)](docs/images/themes/zh/nature.png) |
| **Retro DMG · 复古掌机**<br>[![Retro DMG gyro controls · 复古掌机陀螺仪控台](docs/images/themes/zh/retro.png)](docs/images/themes/zh/retro.png) | **Famicom Retro · 红白机**<br>[![Famicom Retro gyro controls · 红白机陀螺仪控台](docs/images/themes/zh/famicom.png)](docs/images/themes/zh/famicom.png) |
| **Win98 Classic · 复古视窗**<br>[![Win98 Classic gyro controls · 复古视窗陀螺仪控台](docs/images/themes/zh/win98.png)](docs/images/themes/zh/win98.png) | **Super Console · 经典主机**<br>[![Super Console gyro controls · 经典主机陀螺仪控台](docs/images/themes/zh/console.png)](docs/images/themes/zh/console.png) |

</details>

Captured directly from the plugin in a 915 × 412 browser viewport at 2× resolution. The connection and sensor input were simulated. Latency readings are illustrative.

以上均为插件真实网页界面截图，采用 915 × 412 横屏视口、2 倍像素密度。连接及传感器数据为模拟输入，图中延迟不代表真机表现。

## 快速开始

1. 结束旧组件的录制，确认保存成功后停止连接。把 `Virtual_Camera.tox` 拖入 TouchDesigner。
2. 指定 Camera COMP 和最终画面 TOP。只拖相机可用手柄，只拖 TOP 可预览，两项留空进入演示。支持的相机使用 SRT / XYZ、单位缩放，不使用 Look At 或变换驱动。兼容相机的 Pivot 会归零并补偿平移。
3. 保持时间线播放，手机与电脑连接同一可信局域网。点“启动 / 打开连接页”，用系统相机扫码，新组件默认免码。共享网络建议先勾选“需要配对码”，扫码后手动输入电脑显示的 4 个小写字母。开启该选项会断开免码设备。
4. 选择“手机陀螺仪 + 左摇杆”即进入全屏控台。点中间的“开始跟随”，用左摇杆移动、转动手机取景、按住右侧离合调整握姿。若需暂停，先点“暂停跟随”。左上角“预览”可返回取景。
5. 运镜保存在工程目录的 `TDVCam_Takes`。保存失败请先点“重试保存”。本机恢复副本的具体路径见 Textport。若仅存于内存，请勿退出 TouchDesigner。

## Quick start

1. Finish and save any active recording, then stop the previous component. Drag `Virtual_Camera.tox` into TouchDesigner.
2. Assign a Camera COMP and a final TOP. A camera alone enables the gamepad. A TOP alone gives you a preview. Leave both empty for the demo. Use SRT / XYZ, unit scale and no Look At or transform drivers. The plugin resets a supported camera's Pivot and adjusts translation to keep its framing.
3. Keep the timeline running. Connect both devices to the same trusted LAN. Click Start / Open Connection and scan the QR code with the system Camera app. New components allow connections without a code. On a shared network, enable Require Pairing Code. This disconnects guests. Enter the four lowercase letters displayed on the computer after scanning.
4. Choose Gyro + Left Stick to open the full-screen controls. Tap Start Follow. Move with the left stick and aim by turning your phone. Hold Clutch to adjust your grip. Pause following to stop camera movement. Tap Preview to go back.
5. Motion takes are stored in `TDVCam_Takes` beside the project. If saving fails, retry and check Textport for a recovery copy. Keep TouchDesigner open if the take is only in memory.

## 连接与取景 · Connection tips

- 首次使用可以先留空两个输入，确认能看见演示画面，再换成自己的场景。手机陀螺仪需要浏览器允许动作与方向访问。没有传感器权限时，可以改用触屏手柄。
- 仅在可信网络使用免码连接。连接页提供本机 HTTPS 设置说明。录屏前请检查浏览器地址栏和二维码，避免公开局域网地址或配对信息。
- If the preview is empty, check the final TOP and make sure the timeline is playing. Try the built-in scene to distinguish a camera setup issue from a connection issue.
- Allow motion access for gyro control. If the browser blocks sensors, follow the local HTTPS instructions on the connection page or use the touch gamepad. Keep QR codes, addresses and pairing codes out of public recordings.

## 升级 · Upgrading

先保存运镜并停止旧组件，再导入新版并重新指定相机和 TOP。旧工程中的组件不会自动替换。保留原有的录制目录和本机证书。若主屏幕仍显示旧图标，可从新的连接页重新添加快捷方式。

Save your takes and stop the previous component before adding this one. Reassign your Camera COMP and TOP. Existing projects keep their original components. The takes folder and local certificates are reused. If your home screen still shows an older icon, add a fresh shortcut from the new connection page.

## 使用许可 · License

本版插件采用 [Virtual Camera 非商业使用许可 1.0](LICENSE-Virtual-Camera.txt)。非商业项目免费，商用须事先取得作者书面授权。请保留原有署名。禁止冒名、换壳或擅自分发原版和修改版。分享插件请使用[官方下载链接](https://github.com/shuyang979/Virtual-Camera/releases/latest)。

在社交媒体发布插件教程、演示、测评、操作录屏或介绍工作流程时，请在每条内容的正文、简介、字幕或片尾至少一处注明作者。

> Virtual Camera 插件制作：@会到奇迹山E-Mons

只发布成片，且没有展示或讲解插件时，无需额外署名。署名不能替代商业授权。

Free for noncommercial projects. Get prior written permission for commercial use. Keep all credits. No rebranding or unauthorized redistribution of original or modified copies. Credit **Virtual Camera by @会到奇迹山E-Mons** in each social post featuring the plugin or its workflow. Finished footage alone needs no public credit. [Full license](LICENSE-Virtual-Camera.txt) · [Contact](https://e-mons.com/)

Third-party notice · The download includes `LICENSE-qrcode.txt` for python-qrcode.

## 更多作品与联系 · More from E-Mons

[Website](https://e-mons.com/) · [Patreon](https://www.patreon.com/EMons) · [Gumroad](https://emons.gumroad.com/) · [RedNote (小红书)](https://www.xiaohongshu.com/user/profile/5c28ad8f000000000602ac7e) · [YouTube](https://www.youtube.com/@E-Mons-Youtube)

[Contact for commercial use · 商业授权联系](mailto:shuyangwu979@gmail.com)
