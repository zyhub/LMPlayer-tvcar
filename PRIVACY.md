# LMPlayer TV车机版 隐私政策与权限说明

**生效与更新日期**：2026 年 12 月 3 日
**适用应用**：LMPlayer TV车机版（`com.lm.player.tv`）

---

## 一、产品定位与零数据收集原则

LMPlayer TV车机版是一款专为智能电视、机顶盒与车载横屏打造的本地无损音频及标准 Subsonic / OpenSubsonic 个人媒体库客户端工具。开发者不运营任何中心化用户账号服务器，**不收集、不统计、不向开发者或任何第三方广告/分析平台上传您的个人信息、设备标识或听歌行为数据**。

## 二、本地存储与网络通信说明

1. **服务器连接配置**：您主动添加的私有服务器地址、用户名、API Key 或连接密码仅加密保存于本机应用私有数据库中（通过 Android Keystore 加密存储）。局域网服务器发现仅在您手动点击「扫描局域网」时探测当前局域网内的标准 `/rest/ping.view` 接口。
2. **本机与 U 盘音频扫描**：仅在您同意本政策并主动授予媒体音频读取权限或通过系统目录授权后，在设备本地读取音频标签元数据，文件列表绝不会上传至外部服务器。
3. **媒体流、播客与电台请求**：曲库、封面、歌词、歌单、播客及网络电台请求仅发送至您自行配置的 Subsonic / OpenSubsonic 服务器或您手动添加的流媒体源。
4. **开源歌词库（LRCLIB，可选）**：如您在设置中开启了「开源歌词补全（LRCLIB）」，仅在本地及自建服务端均无歌词时向 `lrclib.net` 查询曲名与歌手名对应的纯文本同步歌词；您可随时在设置中一键关闭。
5. **应用更新检查**：应用内「检查新版本」仅请求 `https://api.github.com/repos/zyhub/LMPlayer-tvcar/releases/latest` 获取最新版本信息与官方签名 APK 下载地址，强制 HTTPS 传输并在下载安装前核验文件大小、包名与数字签名一致性。
6. **运行诊断与崩溃日志**：仅在本机私有目录记录异常堆栈与帧率/启动诊断统计，供电视与车机无 ADB 场景下自行查看或复制，不会自动上传。

## 三、最小化权限清单

- `READ_MEDIA_AUDIO` / `READ_EXTERNAL_STORAGE`（仅 Android 12 及以下）：扫描与播放本机及外接 U 盘中的音频文件。本应用**不申请** `MANAGE_EXTERNAL_STORAGE`（所有文件访问）高危权限。
- `INTERNET` / `ACCESS_NETWORK_STATE` / `ACCESS_WIFI_STATE` / `CHANGE_WIFI_MULTICAST_STATE`：连接用户自建的 Subsonic / OpenSubsonic 服务器及按需局域网服务发现。
- `POST_NOTIFICATIONS` / `FOREGROUND_SERVICE_MEDIA_PLAYBACK`：用于在后台及车机媒体控制栏保持稳定播放。
- `RECEIVE_BOOT_COMPLETED`（可选）：仅在您主动开启车机「开机自启」选项时生效。
- `REQUEST_INSTALL_PACKAGES`（可选）：仅在您主动确认下载并安装官方更新包时由系统调起安装器。

## 四、数据控制权

您可随时在应用内删除已配置的服务器、清空缓存与诊断日志，或通过系统设置撤回权限并卸载应用以彻底清除全部本机数据。
