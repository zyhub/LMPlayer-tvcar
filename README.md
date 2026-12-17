<p align="center">
  <img src="assets/logo.png" width="88" height="88" alt="LMPlayer TV车机版" />
</p>

<h1 align="center">LMPlayer TV车机版</h1>

<p align="center">适用于智能电视、机顶盒与车载横屏的本地及个人媒体库音乐播放器</p>

<p align="center">
  <a href="https://github.com/zyhub/LMPlayer-tvcar/releases/latest">下载安装包</a> ·
  <a href="CHANGELOG.md">更新日志</a> ·
  <a href="PRIVACY.md">隐私政策</a> ·
  <a href="THIRD_PARTY_NOTICES.md">第三方组件</a> ·
  <a href="https://github.com/zyhub/LMplayer">手机 / 平板版</a> ·
  <a href="LICENSE">许可说明</a>
</p>

## 简介

LMPlayer TV车机版面向电视、盒子和安卓车机横屏设计，与手机版分开发布。

支持直接扫描播放本机或 U 盘里的无损音频，现已原生支持 **飞牛音乐（直连 / FN Connect，无需音桥）**，同时也支持通过标准 **Subsonic 1.16.1 / OpenSubsonic** 协议连接自己部署的个人音乐服务器（柠檬音乐服务端、Navidrome、Gonic、Airsonic 等）。客户端本身不内置任何曲库。

## 界面截图

| 我的 | 搜索 · 点歌台 |
| :---: | :---: |
| <img src="assets/screenshots/01_home.jpg" width="440" alt="我的" /> | <img src="assets/screenshots/02_search.jpg" width="440" alt="搜索点歌台" /> |
| **发现** | **播客与网络电台** |
| <img src="assets/screenshots/03_discover.jpg" width="440" alt="发现" /> | <img src="assets/screenshots/04_podcast.jpg" width="440" alt="播客与网络电台" /> |

| 播放页 · 黑胶唱片 | 播放页 · 巨幕黑胶 |
| :---: | :---: |
| <img src="assets/screenshots/05_player_vinyl.jpg" width="440" alt="播放页 黑胶唱片" /> | <img src="assets/screenshots/06_player_big_vinyl.jpg" width="440" alt="播放页 巨幕黑胶" /> |
| **播放页 · 3D 专辑流** | **播放页 · 封面卡片** |
| <img src="assets/screenshots/07_player_coverflow.jpg" width="440" alt="播放页 3D专辑流" /> | <img src="assets/screenshots/08_player_card.jpg" width="440" alt="播放页 封面卡片" /> |

## 功能

- **电视 / 车机双模式**：首次打开可选择「电视 / 机顶盒」或「车机 / 中控」，遥控器方向键全程可聚焦，车机模式放宽触控区域并减少动画开销。
- **多套播放页样式**：支持黑胶唱片、巨幕黑胶、3D 专辑流、封面卡片等样式切换，支持逐字歌词、曲目 MV 播放与自动收起的底部播控条。
- **扫码登录、扫码点歌与手机联动**：支持局域网免插件扫码配网与外网中转 6 位配对码扫码登录，省去大屏繁琐输入；搜索页内置 6×6 首字母键盘，遥控器和触屏都好按；支持手机扫码点歌（局域网直连 / 外网中转插件双模式）与同账号手机局域网免授权一键直控；车机端支持配合语音助手点歌，优先播放本地已有歌曲。
- **飞牛音乐原生直连**：无需安装音桥插件，支持局域网 / 域名直连及 **FN Connect（FN ID）** 远程访问飞牛 NAS 音乐库，适配遥控器与车机触屏，支持局域网发现、原音质播放、离线缓存以及歌单与收藏同步。
- **多平台自建服务端**：兼容标准 Subsonic / OpenSubsonic 服务端，支持 Token、API Key、Password 鉴权与局域网手动扫描，自动识别服务端扩展（每日推荐、情绪氛围、歌单与收藏同步等）。
- **播客与网络电台**：支持 RSS 播客源管理、收听进度记忆以及 HLS 网络电台直播与收藏。
- **本地播放与音效**：支持 FLAC / WAV / ALAC / APE / MP3 等常见格式、多段 DSP 均衡器以及按输出设备（HDMI / 蓝牙 / USB）切换音效配置。
- **桌面小组件与更新**：提供车机桌面播控小组件；设置页「关于与诊断」支持直接检查本仓库最新 Release 并签名校验更新。

## 下载与升级

在 [Releases](https://github.com/zyhub/LMPlayer-tvcar/releases/latest) 下载最新的 `LMPlayerTV-v2.1.6-release.apk`，用 U 盘拷贝或在设备上直接安装即可。如需外网 / 车机扫码点歌与外网扫码登录，可在服务端安装 [外网扫码中转插件（v1.1.0）](https://github.com/zyhub/LMPlayer-tvcar/releases/tag/jukebox-plugin)。

- 系统要求：Android 6.0 及以上（`arm64-v8a` / `armeabi-v7a` / `x86_64`）
- 应用包名：`com.lm.player.tv`（固定签名，新版本可直接覆盖安装）
- **从 `v1.10.x` 覆盖升级**：因 `v2.0` 起调整了服务端连接和缓存结构，升级后首次启动会清空旧版服务器登录记录并重新弹出用户协议与隐私政策确认框；本机/U盘音频、已下载歌曲、本地歌单、电视/车机模式和音效设置都会保留，确认后到「设置 → 服务器管理」重新添加服务器即可。

## 说明与许可

- 本软件仅用于播放本机音频及连接使用者自行部署的个人媒体库，不提供、不存储也不分发任何版权内容。
- 本软件为独立第三方客户端，与飞牛（fnOS / 飞牛音乐 / FN Connect）及各开源音乐服务端项目均无官方隶属或授权关系，相关名称仅用于说明连接兼容性。
- 隐私与权限说明见 [PRIVACY.md](PRIVACY.md)；第三方开源组件及许可证清单见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
- 自 `v2.0.0` 起采用专有闭源许可（个人可免费下载使用），本仓库仅作安装包发布与更新渠道，详见 [LICENSE](LICENSE)。
