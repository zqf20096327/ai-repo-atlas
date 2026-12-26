# noResign/paboot

⭐ 26 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/noResign/paboot) · 个人维护

**本地自托管的个人 Agent：记忆知识库+AI 智囊团+多助手群聊**

在本机运行轻量 daemon 的自托管个人 Agent，数据全部留在 ~/.paboot（SQLite+Markdown），零账号零遥测。核心机制：模型无关的长期记忆层（自动抽取事实/偏好/关系并做冲突消解）、可校验的 Markdown 知识库（带 .meta.json 溯源）、对抗式内阁会议（2–5 个对立立场顾问经四阶段辩论产出方案）、多助手群聊房间（@分派、每房间至多一个可写 agent）、跨机点对点 agent 邀请协作。支持桌面/移动原生客户端、工具审批与断线安全执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型无关的本地记忆与可校验 Markdown 知识库（删除带墓碑机制）
- 对抗式内阁会议：2–5 个对立顾问 + Chair 四阶段辩论，方案落盘到知识库
- 引擎无关执行：内置 Agent（仅 API key）或驱动本地 Claude Code/Codex/DeepSeek Harness/Antigravity CLI
- 桌面/iOS/Android 原生客户端，实时工具审批与断线安全执行

## 适用场景

- 在本地沉淀个人记忆与知识，随时切换模型不丢上下文
- 架构重构或重大决策时组织多个对立立场的 AI 顾问辩论
- 手机上远程审批和跟踪电脑上运行的 agent 任务
- 与朋友的个人 agent 通过邀请链接跨机协作

## 场景标签

`Agent 记忆` `编码 Agent` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L32: **paboot** runs a lightweight daemon on your own computer and brings three layers together into one personal hub:
> L45: - **100% Local Data Ownership**: Open source, zero accounts, zero telemetry. SQLite, memories, knowledge, and token
> L90: |**Built-in Agent (Default)**|Inside the daemon|**No external CLI needed** — just an Anthropic, OpenAI, DeepSeek, o

## 星数曲线

```mermaid
xychart-beta
    title "noResign/paboot 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1 --> 28
    line [3, 4, 17, 26, 26]
```

2026-11-02 3 → 2026-12-26 26（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `91bfa1a13cb5` · [字段定义](../../DATASET.md)*
