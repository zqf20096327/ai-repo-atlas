# zealotq/qcode

⭐ 3 · Kotlin · MIT · 推送 2026-12-17 · [GitHub](https://github.com/zealotq/qcode) · 个人维护 · 中文 README

**在安卓手机本地运行智能体引擎的 App**

将 Node 24 引擎嵌入安卓 App 进程的智能体运行环境：界面为 Kotlin/Compose 原生壳，引擎与智能体在本地进程内运行，模型直连厂商 API。智能体可通过 ADB 自调试、Root 开关与双向 SSH 操作手机本身，内置 Termux 40 包命令行工具链、CPython 3.12、机上编译安卓 App 的 aapt2/javac/d8/apksigner，并以 Rust 护栏（文件范围硬墙 + 命令底线）约束行为。安装为 APK 侧载（Android 10+，arm64），源码构建需 JDK 21/Android SDK/NDK 等。限制包括 debug 签名、护栏不挡蓄意绕过、机上编译仅支持纯 Java 8 + XML 工程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Node 24 引擎嵌在 App 进程内，手机本地运行，模型直连厂商 API
- ADB 自调试、Root 开关、双向 SSH 三件控制开关
- 内置 Rust 护栏：文件范围硬墙 + 灾难命令底线，提权不免检
- 机上编安卓 App 工具链随包（纯 Java 8 + XML 工程）

## 适用场景

- 在无电脑的情况下让智能体在手机上执行任务
- 让智能体自查内存电耗、装拆 APK、管理手机应用
- 在手机上修改并编译纯 Java 安卓工程并当场安装验证
- 通过 SSH 从电脑驱动手机上的智能体引擎

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: 在手机上本地运行的智能体引擎。服务端、智能体跑在 App 自己的进程里（Node 24），界面是原生安卓程序（Kotlin / Compose）。
> L28: QCode 与「手机上能聊天的 agent」最大的分别：智能体不只对话——它**自己上手操作这台手机**，还能从手机伸手出去。三件开关都在 设置 → 权限。

## 星数曲线

```mermaid
xychart-beta
    title "zealotq/qcode 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `007b0afbf054` · [字段定义](../../DATASET.md)*
