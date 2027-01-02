# AutomatosAI/automatos-ai

⭐ 87 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/AutomatosAI/automatos-ai) · [官网](https://automatos.app) · 组织维护

**自托管 AI 代理操作系统：一台机器运行多代理工作团队**

Automatos AI 以 Docker Compose 自托管形式提供多代理运行平台：用户与单一助手 Auto 对话，由其将任务分派给具备技能、工具与知识的专职代理，产出报告、代码、内容等 Deliverables。本地版 Apache-2.0，无需账号或许可密钥；模型经 OpenRouter、直连 API 密钥或 NVIDIA 托管开源模型接入（600+ 模型、7+ 提供商），应用工具经 Composio（1,500+）。支持 Workflow（YAML）、Mission、Playbook 三种编排，含 RAG 知识库与 Knowledge Graph。iPhone 应用 Automatos Go 处于 TestFlight 测试阶段；托管版 Automatos Studio 计划 2026 年 11 月开启 beta。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单聊天入口 Auto 路由至多代理，产出 Deliverables（报告/代码/内容）
- 600+ 模型经 7+ 提供商注册表接入，1,500+ Composio 工具（自带密钥）
- 自有 Claude Code/Codex/GitHub Copilot CLI 会话可作为会话型代理（本地版专属）
- Workflow/Playbook/Mission 三层编排与 RAG + Knowledge Graph

## 适用场景

- 在自己机器上运行一支 AI 代理团队处理研究与写作任务
- 用 Workflow 与 Playbook 编排可重复的自动化流程
- 通过 Composio 连接外部应用并经审批控制敏感操作
- 将自己的 Claude Code 订阅接入为代理运行时

## 场景标签

`多智能体` `AI 助手` `RAG` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L22: Automatos is an operating system for AI work. You talk to one assistant, **Auto**, and it hands the work to special
> L80: |A shell|**Auto** — one chat that routes your request to the right agent, tool, Workflow or Playbook|
> L85: |Drivers|**1,500+ tools** through Composio and **600+ models across 7+ providers** through one provider registry|

## 星数曲线

```mermaid
xychart-beta
    title "AutomatosAI/automatos-ai 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-13", "2026-12-16", "2027-01-01", "2027-01-02"]
    y-axis "stars" 83 --> 88
    line [84, 85, 86, 87, 87]
```

2026-12-04 84 → 2027-01-02 87（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `143355b151a6` · [字段定义](../../DATASET.md)*
