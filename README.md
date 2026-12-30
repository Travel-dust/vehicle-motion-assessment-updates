# 车辆动态：公开更新仓库

此仓库仅用于发布“车辆动态”Android App 的 APK、版本信息和更新说明。应用源码及原始测试数据仍保存在私有位置，不在此仓库公开。

## 当前版本

- 版本：v0.4.0
- versionCode：5
- applicationId：`com.traveldust.vehiclemotion`
- 最低系统：Android 8.0（API 26）

App 启动时会读取 [`update.json`](update.json)。发现更高 `versionCode` 后，需经用户确认才下载 APK；下载后还会校验文件大小、SHA-256、应用标识、版本号及新旧签名，最后由 Android 系统确认安装。

## 隐私与安全

- 不需要 GitHub 账号，App 中不包含 GitHub 凭据。
- 不上传传感器、定位、测试记录或设备文件。
- 更新地址必须使用 HTTPS。
- 新版 APK 必须沿用原发布签名，才能覆盖安装并保留历史数据。

## 发布新版

1. 在本仓库创建 `vX.Y.Z` 标签对应的 GitHub Release。
2. 将 APK 命名为 `vehicle-motion-X.Y.Z.apk` 并上传到该 Release。
3. 更新 `update.json` 中的版本号、APK 地址、文件大小、SHA-256 和更新说明。
4. 先确认 Release 中的 APK 可以公开下载，再提交版本清单。

`versionCode` 必须逐版递增。不要在此仓库上传签名密钥、原始采集 CSV、定位 JSON 或任何个人数据。
