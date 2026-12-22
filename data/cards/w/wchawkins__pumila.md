# wchawkins/pumila

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/wchawkins/pumila) · [官网](https://pumila.dev) · 个人维护

**面向 Apple Silicon 本地小模型的本地代码 Agent**

在自有硬件上通过 Ollama 全本地运行的终端/编辑器/Web 代码 Agent：一次只驻留一个模型，切换前先卸载其他模型以避免 GPU 内存竞争；针对 4–14B 小模型设计容错缩进的 search/replace 编辑、行窗口文件读取与精简的仓库地图。提供 CLI、支持 Agent Client Protocol 的编辑器接入（Zed、JetBrains、VS Code）与本地 Web UI，默认需逐步审批命令与编辑，git 仓库下可按回合撤销变更。状态为 pre-alpha，支持 macOS/Linux/Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单模型内存管理：切换时先卸载其他模型，适配 Mac 共享内存
- 编辑器接入：pumila acp 支持 Zed/JetBrains/VS Code 的 Agent Client Protocol
- 默认审批制：agent 不能离开项目目录，编辑与命令先询问，每回合可撤销
- 按内存给出模型与上下文大小建议（8/16/24GB 分档）

## 适用场景

- 在 Mac mini 上用本地小模型改代码而不上云
- 在 Zed 或 JetBrains 中以自定义 agent 方式运行代码助手
- CI 或管道中通过 pumila run 以退出码驱动代码修改任务
- 在 Web UI 中浏览项目文件夹并逐条批准 AI 编辑

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **An on-prem code agent built for small local models on Apple Silicon Macs: the Mac mini and the smaller Mac Studio.
> L5: pumila runs entirely on your own hardware through Ollama. No cloud API, no telemetry.
> L16: > **Status: pre-alpha.** The agent works in the terminal, in editors (Zed, JetBrains IDEs, VS Code) and in a web UI

## 星数曲线

```mermaid
xychart-beta
    title "wchawkins/pumila 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-22"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-20 5 → 2026-12-22 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ee0480a92221` · [字段定义](../../DATASET.md)*
