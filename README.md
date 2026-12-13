# Flo on Desk

两款为 [Clawd on Desk](https://github.com/rullerzhou-afk/clawd-on-desk) 制作的 Flo 桌宠皮肤。像素版保留一片叶子的造型，立体版用分层图像表现头部、尾巴和手脚的动作。每款包含 31 段 SVG 动画。

| 皮肤 | 版本 | 下载 |
| --- | --- | --- |
| Flo 2D · Pixel | 4.0.1 | [Flo-2D.zip](https://github.com/LeaflowNET/flo-on-desk/releases/latest/download/Flo-2D.zip) |
| Flo 3D | 4.16.0 | [Flo-3D.zip](https://github.com/LeaflowNET/flo-on-desk/releases/latest/download/Flo-3D.zip) |

## 安装

1. 下载上表中的单款 ZIP，打开 Clawd 设置里的「主题」。
2. 选择「导入 Clawd 主题包（.zip）」，选中下载的文件。
3. 在「用户主题」中选择 Flo。已有旧版时，可先备份旧版文件夹，再替换同名目录。

也可以将 [themes](themes) 下所需的整个文件夹复制到 Windows 的 `%APPDATA%\clawd-on-desk\themes`，然后刷新主题列表。

[下载离线互动预览](https://github.com/LeaflowNET/flo-on-desk/releases/latest/download/preview.html) 后在浏览器打开，可以切换两种风格，分类查看、放大和重播。预览中的短动作会循环演示，桌宠中的触发由 Clawd 控制。

## 四种小互动

![从左到右为烦躁、吹泡泡、绘制设计、设计完成。上排为 3D，下排为 2D。](docs/interaction.gif)

- **烦躁**　在普通待机时快速点两三下再停手，有机会出现问号和叹气，也可能向一侧看。四连点会触发另一组反应。
- **吹泡泡**　空闲时会随机播放，也可能选中阅读、张望或追光。
- **绘制设计**　Clawd 收到 `claude-design` 提示时，Flo 会画叶子。
- **爱心眼**　带设计提示的任务完成时出现。普通任务完成时，Flo 会欢跳。

## 2D 拖拽

![像素版拖拽调整前后对比](docs/drag.gif)

按住并移动鼠标，叶片会眯起眼睛、悬摆，变向时向后回摆。放大预览中的「被提起」卡片，可按住左右拖动体验。单击仍由 Clawd 处理。

## 使用说明

- 眼睛跟随和绕圈眩晕适用于普通待机。沿同一方向绕眼睛中心两圈，避免中途停顿。
- 设计、调试、耳机和多任务协作依赖相应的宿主事件。当前皮肤不含迷你模式或螃蟹专用配饰。
- 形象参考 [Leaflow Flo](https://leaflow.net/mascot/)，交互参考 [Clawd on Desk](https://github.com/rullerzhou-afk/clawd-on-desk)。
