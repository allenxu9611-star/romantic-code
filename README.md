# 冬日来信 · Romantic Code V3

两颗星画完一颗心，银河落进水晶球，跨年钟声敲出 2027。想直接送给朋友，可以下载配乐视频。想把名字写进画面，选对应的网页文件。

![双星告白、银河圣诞水晶球和 2027 跨年烟花的成片截图](preview.jpg)

| 作品 | 配乐视频 | 网页源码与封面 |
| --- | --- | --- |
| 双星告白 · 这次，不撤回了 | [下载 MP4 · 16 秒](https://raw.githubusercontent.com/allenxu9611-star/romantic-code/main/heart.mp4) | [heart.html](heart.html) · [封面](heart.jpg) |
| 银河圣诞水晶球 · 偷走银河，送给你 | [下载 MP4 · 20 秒](https://raw.githubusercontent.com/allenxu9611-star/romantic-code/main/snow.mp4) | [snow.html](snow.html) · [封面](snow.jpg) |
| 2027 跨年烟花 · 零点的邀请 | [下载 MP4 · 16 秒](https://raw.githubusercontent.com/allenxu9611-star/romantic-code/main/midnight.mp4) | [midnight.html](midnight.html) · [封面](midnight.jpg) |

## 改成你的专属贺卡

1. 点开表里的 HTML 文件，在 GitHub 文件页选择 **Download raw file**，保存到电脑。用支持 WebGL 的浏览器打开，轻点画面重播。
2. 用文本编辑器打开文件，找到开头的 `const BLESSING`，修改双引号里的文字。保存为 UTF-8，刷新网页即可看到新文案。
3. 想一次看完三款，单独下载 [index.html](index.html) 即可。轻点画面切换，开头的 `words` 数组按表格顺序存放三句文案。

网页内嵌 Three.js，可离线播放。网页动画无声，修改文字不会改变已导出的 MP4。视频规格为 1080 × 1920、30 帧每秒。

## 发给豆包的改字指令

把你选的 HTML 文件连同对应的一句话发给豆包，把示例名字或地点换成自己的。

**双星告白**

> 请编辑我上传的 heart.html，把开头 BLESSING 的值改成“小雨，我喜欢你”。保留双星轨迹、心跳和原有时间轴，返回可离线打开的完整 HTML 文件。

**银河圣诞水晶球**

> 请编辑我上传的 snow.html，把开头 BLESSING 的值改成“小雨，送你一整条银河。”。保留树顶星芒、光轨和最后的水晶球，返回可离线打开的完整 HTML 文件。

**2027 跨年烟花**

> 请编辑我上传的 midnight.html，把开头 BLESSING 的值改成“新年第一面，江边见好吗？”。保留倒计时、烟花与配色，返回可离线打开的完整 HTML 文件。
