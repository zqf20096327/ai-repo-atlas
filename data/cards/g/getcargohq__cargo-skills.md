# getcargohq/cargo-skills

⭐ 27 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/getcargohq/cargo-skills) · [官网](https://getcargo.ai) · 组织维护

**给 AI 编码 agent 提供 GTM 工程技能：找线索、验证邮箱、CRM 同步**

十九个面向销售与市场（GTM）工程的 agent 技能，可安装进 Claude Code、Codex、Cursor、Grok 等 skills.sh 兼容 agent，用于构建线索清单、查找并验证邮箱与电话、按数据提供商瀑布式 enrich、线索评分、撰写外联、同步 CRM、监控招聘/融资/技术栈等购买信号。技能通过 Cargo CLI 调用 Cargo 平台（150+ 集成、50+ 按次计费数据提供商），新账号送 100 免费 credits，30 天有效。提供 skills 安装、原生 agent 插件、托管 MCP 三种接入通道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个 GTM 技能：线索搜索、邮箱/电话验证、瀑布式 enrich、线索评分、CRM 同步、购买信号监控
- 运行于 Cargo CLI：150+ 集成、50+ 数据提供商、按动作计费的成本表
- 多种接入通道：skills.sh 安装、四格式 agent 插件、托管 MCP 服务器
- 插件含只读命令白名单审批 hook 与 CLI 版本 pin 机制

## 适用场景

- 让 agent 帮我找到目标公司的销售 VP 并批量验证邮箱
- 用融资、职位变动等信号自动监控潜在客户动态
- 把 CSV 联系人批量补全公司规模、融资阶段与技术栈
- 把 enrich 结果同步到 HubSpot/Salesforce 等 CRM

## 场景标签

 · 领域:销售/营销（GTM）工具

## 证据(README 行号)

> L7: Nineteen agent skills that turn Claude Code, Codex, Cursor, Grok Bot, Grok Build, and any skills.sh-compatible agent
> L9: They run on the Cargo CLI against Cargo, the AI-native revenue infrastructure: **150+ integrations** (HubSpot, Sales
> L41: That URL serves a short install skill written for the agent to execute: it installs the latest `@cargo-ai/cli` from

## 星数曲线

```mermaid
xychart-beta
    title "getcargohq/cargo-skills 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-26", "2026-12-20"]
    y-axis "stars" 23 --> 28
    line [24, 26, 27, 27]
```

2026-11-21 24 → 2026-12-20 27（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `151796622d20` · [字段定义](../../DATASET.md)*
