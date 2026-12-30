# 智能鞋垫与动捕设备更新

从 [Android 安装包目录](app/) 下载完整的 `.apk` 文件。**1.0.156（157）及更早版本需要手动安装一次 1.0.157（158）或更新版本**，之后即可在 App 内检查更新。

## 当前版本

| 产品 | 下载目录 | 更新清单 |
|---|---|---|
| Android 手机端 | [app](app/) | [app-lab-meta.json](app/app-lab-meta.json) |
| 8 路鞋垫 | [8ch](8ch/) | [firmware-meta.json](8ch/firmware-meta.json) |
| 16 路鞋垫 | [16ch](16ch/) | [firmware-meta.json](16ch/firmware-meta.json) |
| 腰部与双腕动捕 | [mocap](mocap/) | [firmware-meta.json](mocap/firmware-meta.json) |
| 实验方案 | [experiments](experiments/) | [manifest.json](experiments/manifest.json) |

请在 App 内选择与硬件一致的型号进行固件升级。每个产品的清单与安装文件存放在同一目录。基准版本和文件摘要匹配时，App 可使用 `.cp01` 差分包。手动安装 Android 应用请使用完整 APK。

## 历史文件

[archive](archive/) 保留[旧版手机端](archive/app/)、[旧版 16 路固件](archive/16ch/)、[8 路诊断固件](archive/8ch-diagnostics/)和[五节点系统](archive/five-node/)。当前 App 不从归档目录读取更新。
