# devcristianlopez/lemoria-agents

⭐ 17 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/devcristianlopez/lemoria-agents) · [官网](https://agents.lemoria.org/) · 个人维护

**为 OpenCode 安装一个 agent 与十二个社区 skills 及管理 CLI**

将 OpenCode 安装转换为带工程方法的开发环境：一个名为 lemoria 的 primary agent（直接编辑代码、按任务加载 skill、提交前验证）加十二个原样 vendor 化的社区 skills（TDD、调试、code review、安全、Postgres 等），以 markdown 文件形式分发。附带 Click 编写的 CLI 负责安装/卸载、frontmatter 校验（agent sync）、本地遥测（读取 opencode.db 统计会话/令牌/成本）与预算设定。可选接入 Lemoria MCP 保存跨会话记忆，无 key 时功能不受影响；无服务器、数据库或容器依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 agent 加 12 个社区 skills，按 id 按需加载，markdown 为唯一事实来源
- 8 步安装器支持全局/项目两种模式，uv→venv→pip 链路兼容 PEP 668
- 本地遥测：从 opencode.db 只读汇总会话、tokens 与成本，支持月度预算与 Omarchy 面板
- 可选 Lemoria MCP 持久化决策与过程记忆，166 个测试覆盖

## 适用场景

- 在 OpenCode 中用统一 agent 与 skills 做日常开发任务
- 统计多个 agent 会话的令牌消耗与成本并设预算
- 跨会话保存开发决策与流程以便任务续接

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: **Lemoria Agents** es el paquete que convierte una instalación de OpenCode en un
> L38: - **Telemetría local**: sesiones, tokens y costo por agente desde `opencode.db`,

## 星数曲线

```mermaid
xychart-beta
    title "devcristianlopez/lemoria-agents 星数(近 2 点)"
    x-axis ["2026-12-09", "2027-01-02"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-12-09 17 → 2027-01-02 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b1c5e892cb8f` · [字段定义](../../DATASET.md)*
