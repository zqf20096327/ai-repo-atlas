# PersianBearStudio/arc-beta-0.11

⭐ 3 · Python · 推送 2026-12-31 · [GitHub](https://github.com/PersianBearStudio/arc-beta-0.11) · 组织维护

**本地优先的桌面 AI agent，操作电脑并展示思考过程**

A.R.C 是一个本地优先的 AI agent 应用，默认以 Rust 编写的 arc-core 为运行时（axum+tokio+rusqlite，54 个工具），Python 内核作为后备（56 个工具、Whisper 语音、Windows UI Automation）。能力覆盖文件、shell、进程、剪贴板、网页、基于 CDP 驱动 Chrome/Edge 的浏览器操作、截图与视觉提问、git 与测试、长期记忆。每次模型调用将 reasoning_content 流式呈现于思考面板，工具调用以实时步骤展示。高风险操作（shell、删除、kill 等）需人工显式批准。UI 为 React 18 + Tauri 2，波斯语 RTL 优先并配英语界面。提供 Linux/macOS/Windows 安装脚本与预编译核心，依赖 NVIDIA NIM 等兼容 OpenAI 的后端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生 Rust 核心（arc-rs，约 10,200 行，54 工具）与 Python 内核双运行时，同一 API 与 SQLite 存储
- live thinking：reasoning 流、工具调用实时步骤与回答流式输出同面板展示
- 工具按风险分级，高风险动作需人工显式批准（approval gate）
- 浏览器经 CDP 驱动真实 Chrome/Edge/Chromium，含截图与视觉提问

## 适用场景

- 让 agent 代为执行本机文件、shell、浏览器等操作并逐步确认
- 需要查看模型推理过程与每次工具调用记录的本地 agent 使用
- 波斯语/英语双语环境下的桌面自动化

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Autonomous Reasoning Core — a local-first AI agent that doesn't just chat.
> L28: |🖱 **It operates the machine**|Files, bash (Linux/macOS) or PowerShell / cmd (Windows), processes, clipboard, web, 
> L30: |🔐 **Least privilege**|Tools are risk-graded; high-risk actions (shell, delete, kill, clipboard read, JS eval…) pau

## 星数曲线

```mermaid
xychart-beta
    title "PersianBearStudio/arc-beta-0.11 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `682d6000d4bf` · [字段定义](../../DATASET.md)*
