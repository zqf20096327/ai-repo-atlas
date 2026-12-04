# hazukieq/DSH-Mobile-with-Termux

⭐ 3 · Kotlin · MIT · 推送 2026-11-19 · [GitHub](https://github.com/hazukieq/DSH-Mobile-with-Termux) · 个人维护 · 中文 README

**在 Android 上运行 DeepSeek Harness 引擎并打包 Termux 环境的 Agent 应用**

将适配 Android 的 DeepSeek Harness 引擎、WebUI、Node.js 与 Termux 用户态打包为单个 APK，无需 Root、无需电脑、无需另装 Termux。Agent 通过无障碍服务读取并操作手机界面（点击、滑动、输入、截图），内置本地 OCR 与可选图标检测识别界面，共享 Termux 环境提供 PTY 终端与 pkg/apt 装包。APK 不附带对话模型，需自行配置模型服务地址与 API Key。安装需 Android 8.0+，跨应用截图需 Android 11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 引擎、WebUI、Node.js 与 Termux 用户态打包进单个 APK，无需 Root
- 无障碍服务驱动的手机操作：读屏、点击、滑动、输入、截图
- 本地 OCR（随包 ML Kit，可选 PP-OCRv6）与图标检测识别界面
- 内置 PTY 终端，与引擎共享 Termux 环境，支持 pkg/apt 安装工具

## 适用场景

- 让 Agent 直接操作手机应用界面完成自动化任务
- 在手机终端里用命令行工具处理和分享文件
- 通过局域网 WebUI 在其他设备上访问手机里的引擎

## 场景标签

`GUI 自动化` `OCR` · 领域:效率与自动化

## 证据(README 行号)

> L9: DSH Mobile 将适配 Android 的 DeepSeek Harness 引擎、WebUI、Node.js 和 Termux 用户态打包进 APK。
> L21: |手机操作|授权无障碍后读取界面、点击、滑动、输入和截图，通过本地能力桥供 Agent 使用|
> L22: |界面识别|默认使用随包 ML Kit；可选进程内 PP-OCRv6 和图标检测，OCR 无需安装 Python|

## 星数曲线

```mermaid
xychart-beta
    title "hazukieq/DSH-Mobile-with-Termux 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-04"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-04 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `9f012c42f902` · [字段定义](../../DATASET.md)*
