# 抽卡模拟器 / Video Picker

本地视频抽卡机：3D 旋转门预览条目，点「抽取」随机播放视频，背景跟随当前立绘。单文件 HTML，双击即用，无依赖、无联网。

A local video picker with a 3D carousel, weighted random draw, fullscreen playback, and a background that follows the current cover art. Single HTML file — no install, no dependencies, no network calls.

## 功能

- **3D 旋转门** — 每个上架条目一个门，左右旋转预览
- **两个按钮** — 「播放当前」播当前门对应条目；「从集合抽取」在所有上架条目里按权重随机抽一个
- **全屏播放** — 视频铺满，播完显示立绘，可跳过
- **背景跟随** — 默认用当前条目的图虚化铺底；可在设置里开启自定义背景图
- **仓库机制** — 「默认」卡池是仓库；条目归属选「合集1」即上架，留空即不下架
- **配置导入/导出** — JSON 文件

## 使用

双击 `启动.bat` 或直接用浏览器打开 `index.html`。

所有素材（图片/视频）**不在仓库里**（版权原因）。自己放素材：

1. 建一个文件夹（默认叫 `视频`，可在设置里改）
2. 把图片、视频文件放进去
3. 设置 → 卡池 → 每个条目填「图片」「媒体」的文件名
4. 归属选「合集1」上架，旋转门就会出现这个条目

推荐格式：图片 jpg/png，视频 **mp4（H.264 + AAC）** 兼容最好。

## 技术

纯 HTML + CSS + JS，配置存浏览器 localStorage。无后端、无框架。

## License

MIT — 代码随便用。你添加的图片视频归各自版权方所有，别把有版权的素材提交到公开仓库。
