# nitrictech/sugabots

⭐ 99 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/nitrictech/sugabots) · [官网](https://sugabots.ai) · 组织维护

**自托管工作区：人与 AI agent 协作完成任务**

Sugabots 是自托管的多人与 AI agent 协作工作区：用户创建 bot 并组织进共享 pod，线程内可使用内置工具与 MCP 连接，bot 之间可互相求助且过程留痕。每个 bot 可绑定不同模型（Anthropic、OpenAI、兼容服务或本地模型），支持定时/webhook/GitHub 事件触发任务、工具调用审批、代码沙箱、用量计费统计与角色权限。数据存于用户自有数据库；通过一键脚本或 Docker 部署，需 Docker 与 Docker Compose。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 共享 pod 中多人可见相同的聊天、结果与审批记录
- 每个 bot 可配置不同模型，包括本地模型服务器
- 支持 Linear、Notion、Stripe、Jira、任意 MCP server 与 HTTP API 接入，工具调用可设审批
- 定时任务/webhook/GitHub 事件触发，bot 可在隔离沙箱运行代码

## 适用场景

- 团队在共享空间里与多个 bot 协作起草回复、核对折扣
- 给 bot 安排每日定时任务并回看其产出
- 接入自有 API 与 MCP server，让 bot 在审批下执行工作
- 自托管并统计各 bot/模型的用量与成本

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: Sugabots is a self-hosted workspace where people and AI agents work together.
> L9: Everything stays in your own database. Bots use the model providers you choose,
> L51: Connect Anthropic, OpenAI, any OpenAI- or Anthropic-compatible service, or a

## 星数曲线

```mermaid
xychart-beta
    title "nitrictech/sugabots 星数(近 19 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-20", "2026-11-23", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 32 --> 105
    line [41, 43, 44, 45, 46, 47, 38, 54, 60, 79, 86, 89, 91, 92, 94, 95, 97, 98, 99]
```

2026-10-28 41 → 2026-11-30 99（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `2ccb153db1a5` · [字段定义](../../DATASET.md)*
