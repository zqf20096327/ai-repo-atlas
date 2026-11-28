# pht88888888/DSHAPP

⭐ 86 · JavaScript · MIT · 推送 2026-11-21 · [GitHub](https://github.com/pht88888888/DSHAPP) · 个人维护 · 中文 README

**Android 客户端：内置 Termux+Node 在手机上运行 DSH 编码 Agent**

把桌面端 DSH（DeepSeek Harness）移植到 Android 的客户端：APK 内置 Termux bootstrap 与 arm64 Node 运行时，其上运行 DSH 引擎，UI 复用官方 Web GUI 并由内置插件做窄屏适配。提供 system（系统 WebView）与 gecko（内置 GeckoView）两种内核的 APK，二者包名不同可同装。bash、文件读写、grep/glob、终端 PTY 等 Agent 工具可用；另含悬浮球、UI 调试、救援模式与诊断导出。仅支持 arm64-v8a，targetSdk 28，只能侧载安装；从源码构建需 JDK 17 并自备约 135MB 构建资产。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- APK 内置 Termux bootstrap 与 arm64 Node，Node 上运行 DSH 引擎
- bash、文件读写、grep/glob、终端 PTY 等工具在手机上可用
- system/gecko 双内核 APK，applicationId 不同可同装
- 救援模式提供四级降级阶梯与 App 内自助摘除

## 适用场景

- 在手机上运行 AI 编码 Agent 修改项目文件
- 在系统 WebView 被裁剪的老设备上用 GeckoView 内核版本运行
- 通过 UI 调试工具让 Agent 自查屏幕并做端到端测试

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L22: DSH for Android 把桌面端 DSH（DeepSeek Harness）原样搬进手机：
> L23: APK 内置 Termux 环境跑一个 Node，Node 上跑 DSH 引擎，再用 WebView 加载 DSH 自带的 Web GUI。
> L38: - **Agent 能力不打折** —— `bash`、文件读写、`grep`/`glob`、终端 PTY 全部可用，模型能真的改你的项目。

## 星数曲线

```mermaid
xychart-beta
    title "pht88888888/DSHAPP 星数(近 22 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-28"]
    y-axis "stars" 47 --> 89
    line [53, 58, 60, 62, 64, 66, 65, 67, 50, 76, 77, 78, 77, 76, 78, 79, 80, 81, 83, 85, 86, 86]
```

2026-10-26 53 → 2026-11-28 86（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `7db9845ad437` · [字段定义](../../DATASET.md)*
