# FV

构建与归档，私有。

每个版本目录里放同一次交付的两件套：启动器与兼容层，一一对应。

| 版本 | 启动器 | 兼容层 | 说明 |
|---|---|---|---|
| `builds/v1.0.0/` | `PlayLauncher.exe` 2,052,608 B | `victory.exe` 18,779,136 B | 补丁区只剩选目录；兼容层不带统计 |
| `builds/v1.0.1/` | `PlayLauncher.exe` 2,025,472 B | `victory.exe` 18,787,328 B | 三处名称统一 PLAY GTA6；兼容层每秒写 F3 统计到 `%LOCALAPPDATA%\victory\logs\f3-stats-*.csv` |

源码对应提交见各自仓库标签：`launcher` 的 `v1.0.x`、`victory` 的 `v1.0.x`。
