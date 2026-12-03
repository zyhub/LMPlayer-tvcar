<p align="center">
  <img src="assets/logo.png" width="96" height="96" alt="LMPlayer TV车机版 Logo" />
</p>

<h1 align="center">LMPlayer TV车机版</h1>

<p align="center">
  <strong>专为智能电视、机顶盒与车载横屏打造的本地无损与标准 Subsonic / OpenSubsonic 个人音乐库播放器</strong>
</p>

<p align="center">
  <a href="https://github.com/zyhub/LMPlayer-tvcar/releases/latest">
    <img src="https://img.shields.io/badge/Release-v2.0.1-E53935?style=flat-square" alt="Release v2.0.1" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Android%20TV%20%2F%20Car%206.0%2B-3DDC84?style=flat-square" alt="Android TV / Car 6.0+" />
  <img src="https://img.shields.io/badge/Protocol-Subsonic%20%2F%20OpenSubsonic-1976D2?style=flat-square" alt="Subsonic / OpenSubsonic" />
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-Proprietary-546E7A?style=flat-square" alt="Proprietary License" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/zyhub/LMPlayer-tvcar/releases/latest">下载正式版 APK</a> ·
  <a href="#从-v110x-老版本升级说明">老版本升级说明</a> ·
  <a href="CHANGELOG.md">更新日志</a> ·
  <a href="PRIVACY.md">隐私政策</a> ·
  <a href="THIRD_PARTY_NOTICES.md">第三方开源声明</a> ·
  <a href="https://github.com/zyhub/LMplayer">Android 手机 / 平板版</a>
</p>

---

## 产品定位与简介

**LMPlayer TV车机版 v2.0** 是一款专为 **智能电视、电视盒子与车载横屏中控** 深度调优的高保真本地音乐与 **标准 Subsonic 1.16.1 / OpenSubsonic 个人媒体库客户端**。

- **大屏双生态交互适配**：首次启动可选「电视 / 机顶盒」或「车机 / 中控」模式；电视端全程支持遥控器方向键（D-Pad）精准焦距导航，车机端优化横向触控热区、桌面小组件与低内存流畅渲染。
- **多平台个人服务端通用兼容**：全面支持标准 Subsonic 1.16.1 / OpenSubsonic 开放协议与扩展探测，可自由连接您自行部署的 **飞牛音乐（音桥）**、**柠檬音乐服务端**、**Navidrome**、**Gonic**、**Airsonic** 等个人音乐服务器，亦支持无网状态下直接读取 U 盘 / 车机本机无损音频。
- **简洁纯净的客户端体验**：专注于本地/U 盘音频解码与个人服务器曲库管理，客户端本身不内置、不存储、不分发任何音频或版权内容，权限按需申请、无广告无追踪。

---

## 核心特性（v2.0.0 正式版）

- **标准 Subsonic / OpenSubsonic 协议支持**：支持 Token、API Key 与 Password 鉴权，支持按需局域网发现个人服务端、自动探测扩展能力（同步歌词、歌单同步、播客、电台目录、每日推荐与排行等）。
- **大屏三套播放主题与同步歌词**：支持黑胶唱片、专辑卡片流与全屏大封面歌词模式，共用优雅悬浮控制胶囊，针对低算力车机与机顶盒优化帧率与显存占用。
- **点歌台与车载语音点歌**：内置点歌台首字母 6×6 标准键盘快搜（适配各类横屏纵横比不挤压变形），支持联动车机语音助手点歌并优先匹配本机/已下载音频。
- **现代大屏播客与网络电台**：发现页融合「播客 · 网络电台」大卡，提供现代化大屏播客与 HLS 网络电台播放及收藏管理，支持台标与封面自动回退展示。
- **本机 / U 盘无损与 DSP 音效**：基于 AndroidX Media3（ExoPlayer）音频内核，支持多段均衡器及按输出设备（HDMI / 蓝牙 / USB / 耳机）自动切换音效配置。
- **隐私安全与内置更新校验**：凭据采用 Android Keystore 加密存储；未确认启动协议前不主动联网、扫描或续播；内置 HTTPS + 签名指纹强校验在线更新通道。

---

## 下载与安装

前往本仓库 [**Releases 页面**](https://github.com/zyhub/LMPlayer-tvcar/releases/latest) 下载最新正式版安装包，可通过 U 盘拷贝安装或在设备端直接在线更新：

- **安装包名称**：`LMPlayerTV-v2.0.1-release.apk`
- **应用包名**：`com.lm.player.tv`
- **系统要求**：Android 6.0（API 23）及以上智能电视 / 机顶盒 / 车载安卓车机
- **支持架构**：`arm64-v8a`、`armeabi-v7a`、`x86_64`
- **签名延续**：沿用官方固定发布签名，支持直接覆盖安装升级；应用内「设置 → 关于与诊断 → 检查新版本」将自动检测本仓库最新 Release 并自动匹配含 `tv` 标识的专属安装包。

> 如需手机或平板版本，请前往 [**LMPlayer 手机 / 平板版（zyhub/LMplayer）**](https://github.com/zyhub/LMplayer)。

---

## 从 v1.10.x 老版本升级说明

`v2.0.0` 升级了全新的服务端连接与本地缓存结构，沿用官方固定签名与包名（`com.lm.player.tv`），支持在设备端在线检测更新或通过 U 盘直接覆盖安装：

1. **自动重置旧版服务器登录与历史在线缓存**：覆盖升级后首次启动将自动重置旧版服务器登录配置与历史在线缓存，并重置内存鉴权与发现页缓存。
2. **确认新版用户协议与隐私政策**：升级后首次启动会弹出大屏遥控器/触屏双适配的新版《用户协议与隐私政策》，点击「同意并继续」即可进入应用。
3. **本机与个性化数据完整保留**：您本机/U 盘扫描的本地音频、已下载曲目、本地自建歌单、电视/车机平台模式选择、DSP 均衡器、流畅模式及外观主题均会完整保留。
4. **重新添加个人服务端**：进入应用后前往「设置 → 服务器管理」，使用标准 Subsonic / OpenSubsonic 地址与凭据重新添加您的个人服务端即可恢复在线曲库与歌单同步。

---

## 服务端兼容性

| 个人媒体服务端 | 协议支持 | 鉴权方式 |
| :--- | :--- | :--- |
| **飞牛音乐（音桥）** | Subsonic / OpenSubsonic | Token / API Key |
| **柠檬音乐服务端** | Subsonic / OpenSubsonic + 扩展探测 | Token / API Key |
| **Navidrome** | Subsonic 1.16.1 / OpenSubsonic | Token / Password |
| **Gonic / Airsonic / Lightweight Subsonic** | Subsonic 1.16.1 | Token / Password |

---

## 隐私说明与开源致谢

- **隐私与权限说明**：本应用不运营中心化用户服务器，不收集任何个人隐私或统计追踪数据，详情请参阅 [**PRIVACY.md**](PRIVACY.md)。
- **第三方开源组件致谢**：本应用在构建与运行过程中使用了 AndroidX & Jetpack Compose、Media3、Room、OkHttp、Retrofit、Gson、Coil、Conscrypt、Android Core Library Desugaring 等优秀开源组件。完整依赖清单、版权归属及许可证说明请参阅 [**THIRD_PARTY_NOTICES.md**](THIRD_PARTY_NOTICES.md)。

---

## 免责声明与许可说明

1. **技术中立与版权声明**：LMPlayer TV车机版仅作为纯本地/U 盘音频播放与标准 Subsonic / OpenSubsonic 个人媒体库客户端软件，不提供、不存储、不代理亦不分发任何版权媒体内容。请确保您播放的本地音频及接入的自建服务端资源均具备合法来源并遵守当地法律法规。
2. **分发许可**：自 `v2.0.0` 正式版起，LMPlayer TV车机版采用专有闭源许可（`All Rights Reserved`）以官方二进制安装包形式免费向个人用户发布，本仓库作为官方正式发布页与更新渠道使用（不含闭源业务源代码）。详见 [**LICENSE**](LICENSE)。
