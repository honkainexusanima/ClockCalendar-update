# ClockCalendar-update

「时钟日历」应用内检查更新使用的清单仓库。

`update.json` 字段：`versionCode` / `versionName` / `apkUrl`（优先 CDN）/ `apkUrlGithub` / `apkUrlDoubao` / `size` / `sha256` / `notes` / `updated`。

应用侧读取顺序：GitHub Contents API（raw）→ `raw.githubusercontent.com` 直链回退。
