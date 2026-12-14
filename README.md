# Flo on Desk

两款为 [Clawd on Desk](https://github.com/rullerzhou-afk/clawd-on-desk) 制作的 Flo 桌宠皮肤。像素版保留一片叶子的造型，立体版用分层图像表现头部、尾巴和手脚的动作。每款包含 33 段 SVG 动画。

| 皮肤 | 下载 | 动作说明与动图 | 离线预览 |
| --- | --- | --- | --- |
| Flo 2D · Pixel 4.1.2 | [2D 安装包](https://github.com/LeaflowNET/flo-on-desk/releases/download/2d-v4.1.2/Flo-2D.zip) | [像素版 33 段](docs/2d.md) | [2D 预览](https://github.com/LeaflowNET/flo-on-desk/releases/download/2d-v4.1.2/Flo-2D-preview.html) |
| Flo 3D 4.17.2 | [3D 安装包](https://github.com/LeaflowNET/flo-on-desk/releases/download/3d-v4.17.2/Flo-3D.zip) | [立体版 33 段](docs/3d.md) | [3D 预览](https://github.com/LeaflowNET/flo-on-desk/releases/download/3d-v4.17.2/Flo-3D-preview.html) |

两款独立发布，任选一款即可安装。每份安装包都附有自己的说明和离线预览。

[并排查看全部 66 张动图](#动作图鉴) · [下载双版播放器](https://raw.githubusercontent.com/LeaflowNET/flo-on-desk/main/player.html)

## 逐个看动作

保存 `player.html` 后用浏览器打开。可以单看 2D 或 3D，也可以并排比较。按左右键切换，空格暂停，拖动进度条查看细节。

## 两个小彩蛋

![晒太阳发芽和月夜萤火](docs/sun-moon.gif)

在「晒太阳发芽」中，Flo 望向太阳，头顶的两片嫩叶展开，花苞慢慢绽放。在「月夜萤火」中，Flo 追着萤火虫看，等小光点飞近了就笑眯眯地闭上眼睛。

两段都无需配饰，随时都有机会触发。普通待机时连续快速点击四次，在默认设置下会从四段回应中随机选一段。空闲随机动作也能选中彩蛋。工作、漫步或勿扰状态可能阻止触发。想指定观看，可打开离线预览的「彩蛋」分类。

## 安装

1. 下载上表中的单款 ZIP，打开 Clawd 设置里的「主题」。
2. 选择「导入 Clawd 主题包（.zip）」，选中下载的文件。
3. 在「用户主题」中选择 Flo。已有旧版时，可先备份旧版文件夹，再替换同名目录。

也可以将 [themes](themes) 下所需的整个文件夹复制到 Windows 的 `%APPDATA%\clawd-on-desk\themes`，然后刷新主题列表。

[下载离线互动预览](https://github.com/LeaflowNET/flo-on-desk/releases/latest/download/preview.html) 后在浏览器打开，可以切换两种风格，分类查看、放大和重播。预览中的短动作会循环演示，桌宠中的触发由 Clawd 控制。

## 从待机到思考

Flo 3D 先抬眼，再屈身坐下，脚掌向前慢慢展开。整个过渡约 0.7 秒，随后保持坐姿，视线跟着气泡移动。

![左侧为旧版，右侧为新版的坐下过渡](docs/idle-to-thinking.gif)

## 四种小互动

![从左到右为烦躁、吹泡泡、绘制设计、设计完成。上排为 3D，下排为 2D。](docs/interaction.gif)

- **烦躁**　在普通待机时快速点两三下再停手，有机会出现问号和叹气，也可能向一侧看。四连点会触发另一组反应。
- **吹泡泡**　空闲时举起泡泡棒，连续吹出大小不同的泡泡。
- **绘制设计**　Clawd 收到 `claude-design` 提示时，Flo 会画叶子。
- **爱心眼**　带设计提示的任务完成时出现。普通任务完成时，Flo 会欢跳。

## 2D 拖拽

![像素版拖拽调整前后对比](docs/drag.gif)

按住并移动鼠标，叶片会眯起眼睛、悬摆，变向时向后回摆。放大预览中的「被提起」卡片，可按住左右拖动体验。单击仍由 Clawd 处理。

## 使用说明

- 眼睛跟随和绕圈眩晕适用于普通待机。沿同一方向绕眼睛中心两圈，避免中途停顿。
- 设计、调试、耳机和多任务协作依赖相应的宿主事件。当前皮肤不含迷你模式或螃蟹专用配饰。
- 形象参考 [Leaflow Flo](https://leaflow.net/zh/mascot/)，交互参考 [Clawd on Desk](https://github.com/rullerzhou-afk/clawd-on-desk)。


## 动作图鉴

两版各 33 段。演示动图会循环，实际触发和停留时间由 Clawd 控制。左右拖动与视线变化使用模拟输入。

[彩蛋](#彩蛋) · [互动](#互动) · [日常](#日常) · [工作](#工作) · [反馈](#反馈) · [休息](#休息)

### 彩蛋

| 动作与触发条件 | Flo 2D Pixel | Flo 3D |
| --- | :---: | :---: |
| **晒太阳发芽**<br>普通待机时快速四连点，或由随机空闲动作选中。 | ![像素版晒太阳发芽](docs/actions/2d-sun-bloom.gif) | ![立体版晒太阳发芽](docs/actions/3d-sun-bloom.gif) |
| **月夜萤火**<br>普通待机时快速四连点，或由随机空闲动作选中。 | ![像素版月夜萤火](docs/actions/2d-moon-firefly.gif) | ![立体版月夜萤火](docs/actions/3d-moon-firefly.gif) |

### 互动

| 动作与触发条件 | Flo 2D Pixel | Flo 3D |
| --- | :---: | :---: |
| **烦躁 · 问号与叹气**<br>待机时快速点两三下，有机会触发。 | ![像素版烦躁 · 问号与叹气](docs/actions/2d-react-annoyed.gif) | ![立体版烦躁 · 问号与叹气](docs/actions/3d-react-annoyed.gif) |
| **左侧回应**<br>从角色左侧快速点两三下，有机会触发。 | ![像素版左侧回应](docs/actions/2d-react-left.gif) | ![立体版左侧回应](docs/actions/3d-react-left.gif) |
| **右侧回应**<br>从角色右侧快速点两三下，有机会触发。 | ![像素版右侧回应](docs/actions/2d-react-right.gif) | ![立体版右侧回应](docs/actions/3d-react-right.gif) |
| **连点回应**<br>普通待机时四连点，随机选取。 | ![像素版连点回应](docs/actions/2d-react-double.gif) | ![立体版连点回应](docs/actions/3d-react-double.gif) |
| **连点挥手或侧转**<br>普通待机时四连点，3D 挥手，2D 侧转。 | ![像素版连点侧转](docs/actions/2d-react-double-turn.gif) | ![立体版连点挥手](docs/actions/3d-react-double-wave.gif) |
| **被提起**<br>按住并拖动，变向时回摆。 | ![像素版被提起](docs/actions/2d-react-drag.gif) | ![立体版被提起](docs/actions/3d-flo-drag.gif) |
| **眩晕**<br>普通待机时绕眼睛中心同向转两圈。 | ![像素版眩晕](docs/actions/2d-dizzy.gif) | ![立体版眩晕](docs/actions/3d-dizzy.gif) |

### 日常

| 动作与触发条件 | Flo 2D Pixel | Flo 3D |
| --- | :---: | :---: |
| **待机跟随**<br>普通待机时移动指针。 | ![像素版待机跟随](docs/actions/2d-idle-follow.gif) | ![立体版待机跟随](docs/actions/3d-idle-follow.gif) |
| **自由漫步**<br>开启自由漫步后，由 Clawd 安排行走。 | ![像素版自由漫步](docs/actions/2d-roam.gif) | ![立体版自由漫步](docs/actions/3d-roam.gif) |
| **张望**<br>空闲时随机张望。 | ![像素版张望](docs/actions/2d-idle-look.gif) | ![立体版张望](docs/actions/3d-idle-look.gif) |
| **吹泡泡**<br>空闲时连吹三串，每串三颗。 | ![像素版吹泡泡](docs/actions/2d-idle-bubble.gif) | ![立体版吹泡泡](docs/actions/3d-idle-bubble.gif) |
| **看书**<br>空闲时随机看书。 | ![像素版看书](docs/actions/2d-reading.gif) | ![立体版看书](docs/actions/3d-idle-reading.gif) |
| **追光**<br>空闲时视线追逐光点。 | ![像素版追光](docs/actions/2d-idle-spark.gif) | ![立体版追光](docs/actions/3d-idle-curious-spark.gif) |

### 工作

| 动作与触发条件 | Flo 2D Pixel | Flo 3D |
| --- | :---: | :---: |
| **思考**<br>进入思考状态。3D 版抬眼、屈身坐稳，接着看向左右气泡。 | ![像素版思考](docs/actions/2d-thinking.gif) | ![立体版思考](docs/actions/3d-thinking.gif) |
| **打字**<br>一个工作会话。 | ![像素版打字](docs/actions/2d-typing.gif) | ![立体版打字](docs/actions/3d-typing.gif) |
| **耳机律动**<br>两个工作会话或单个协作代理。 | ![像素版耳机律动](docs/actions/2d-headphones.gif) | ![立体版耳机律动](docs/actions/3d-headphones.gif) |
| **搭建**<br>三个及以上工作会话。Flo 戴上安全帽，低头看准工件再落锤。Flo 戴上安全帽，低头看准工件再落锤。 | ![像素版搭建](docs/actions/2d-building.gif) | ![立体版搭建](docs/actions/3d-building.gif) |
| **三球杂耍**<br>多个协作代理。 | ![像素版三球杂耍](docs/actions/2d-juggling.gif) | ![立体版三球杂耍](docs/actions/3d-juggling.gif) |
| **绘制设计**<br>收到设计任务提示。 | ![像素版绘制设计](docs/actions/2d-designing.gif) | ![立体版绘制设计](docs/actions/3d-designing.gif) |
| **调试检查**<br>收到调试或更新检查提示。 | ![像素版调试检查](docs/actions/2d-debugger.gif) | ![立体版调试检查](docs/actions/3d-debugger.gif) |
| **整理**<br>上下文整理时先向右再向左扫地，两侧各三下。 | ![像素版整理](docs/actions/2d-sweeping.gif) | ![立体版整理](docs/actions/3d-sweeping.gif) |
| **搬运**<br>创建工作树。 | ![像素版搬运](docs/actions/2d-carrying.gif) | ![立体版搬运](docs/actions/3d-carrying.gif) |

### 反馈

| 动作与触发条件 | Flo 2D Pixel | Flo 3D |
| --- | :---: | :---: |
| **完成**<br>普通任务完成。 | ![像素版完成](docs/actions/2d-attention.gif) | ![立体版完成](docs/actions/3d-attention.gif) |
| **设计完成 · 爱心眼**<br>带设计提示的任务完成。 | ![像素版设计完成 · 爱心眼](docs/actions/2d-heart-eyes.gif) | ![立体版设计完成 · 爱心眼](docs/actions/3d-heart-eyes.gif) |
| **等待确认**<br>等待用户确认。 | ![像素版等待确认](docs/actions/2d-notification.gif) | ![立体版等待确认](docs/actions/3d-notification.gif) |
| **遇到问题**<br>出现工具错误。 | ![像素版遇到问题](docs/actions/2d-error.gif) | ![立体版遇到问题](docs/actions/3d-error.gif) |

### 休息

| 动作与触发条件 | Flo 2D Pixel | Flo 3D |
| --- | :---: | :---: |
| **打哈欠**<br>休息前打哈欠。 | ![像素版打哈欠](docs/actions/2d-yawning.gif) | ![立体版打哈欠](docs/actions/3d-yawning.gif) |
| **打盹**<br>站着打盹。 | ![像素版打盹](docs/actions/2d-dozing.gif) | ![立体版打盹](docs/actions/3d-dozing.gif) |
| **放松入睡**<br>从打盹过渡到熟睡。 | ![像素版放松入睡](docs/actions/2d-collapsing.gif) | ![立体版放松入睡](docs/actions/3d-collapsing.gif) |
| **熟睡**<br>进入熟睡。 | ![像素版熟睡](docs/actions/2d-sleeping.gif) | ![立体版熟睡](docs/actions/3d-sleeping.gif) |
| **醒来**<br>从熟睡中唤醒。 | ![像素版醒来](docs/actions/2d-waking.gif) | ![立体版醒来](docs/actions/3d-waking.gif) |

## 许可

© 2026 LeaflowNET。个人使用与社区分发范围见 [LICENSE](LICENSE)。

