# bug-ops/zeph

⭐ 75 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/bug-ops/zeph) · [官网](https://bug-ops.github.io/zeph/) · 组织维护

**面向长时任务的本地/云端记忆优先 AI agent，单 Rust 二进制**

以记忆为核心的终端 AI agent：分层记忆栈（工作上下文、情景、语义、类型化知识图谱）跨会话保留决策依据，SQLite 持久化，多层机制控制写入质量与遗忘。支持多模型路由（按延迟/成本/复杂度分派，自动降级）、技能热加载与失败后自我改进、age 加密密钥库与沙箱工具执行。部署形态覆盖 CLI、TUI 面板、聊天机器人（Telegram/Discord/Slack）与 HTTP 网关，支持 ACP/MCP/A2A 协议。单二进制约 12 MB，无 Python/Node/数据库服务器依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四层记忆栈与类型化知识图谱（MAGMA 边、多跳召回、双时间线边）
- 五种路由策略（EMA/Thompson Sampling/Cascade/LinUCB 等）+ 声誉层
- SKILL.md 技能热加载，失败检测后自动重生成并 Wilson 分数排序
- 安全纵深：加密 vault、Landlock/Seatbelt 沙箱、注入检测、SSRF 五层防护

## 适用场景

- 让 agent 跨天、跨会话维护代码项目的上下文与决策记录
- 全离线运行，本地模型处理文档问答与研究任务
- 接入团队聊天工具作为带权限控制的助手机器人
- 多 provider 场景下按任务难度自动选择模型控制成本

## 场景标签

`模型网关` `多智能体` `聊天机器人` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L5:  **A memory-first AI agent for long-running work — local, cloud, or decentralized.**
> L17: Point it at your code, your documents, or your team chat, and it keeps working across days and sessions — recalling
> L44: |**Put it in your team chat**|Deploy as a Telegram, Discord, or Slack bot with streaming replies, user allowlists, 

## 星数曲线

```mermaid
xychart-beta
    title "bug-ops/zeph 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-09", "2026-12-12", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 65 --> 76
    line [66, 67, 68, 70, 71, 72, 73, 74, 75, 75]
```

2026-11-27 66 → 2026-12-26 75（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `99995f125e86` · [字段定义](../../DATASET.md)*
