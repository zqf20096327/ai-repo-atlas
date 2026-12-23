# microsoft/agentic-agile-template

⭐ 108 · MIT · 推送 2026-12-16 · [GitHub](https://github.com/microsoft/agentic-agile-template) · 组织维护

**面向开发团队的人机协作敏捷开发模板与流程规范**

该仓库提供一套将 Agile 流程与 AI 编码代理结合的起步模板：包含代理引导文件 AGENTS.md（6 步引导对话）、三层可插拔平台适配器（代理工具/issue 跟踪器/CI-CD）、story 与 PR 模板、五价值观十三原则宣言、八维评估框架及示例 issue。团队通过 GitHub "Use this template" 复制后，由代理运行引导对话完成配置，再按 wave 并行执行 story。MIT 许可，README 强调产出具非确定性，需人工把关。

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

- AGENTS.md 通用引导编排器：6 步结构化引导对话，按工具链激活适配器
- 三层适配器架构：代理工具指令、issue 跟踪器集成、CI/CD 配置独立可替换
- 含 manifesto、八维评估框架、回顾模板与两组示例 issue
- mcp.json 提供 GitHub/filesystem/memory 三个 MCP 服务器示例配置

## 适用场景

- 团队采用 AI 编码代理时建立结构化的 backlog 与 story 流程
- 多代理按 wave 并行执行互相独立的 story 并在审查门统一合并
- 度量人机协作效果（首过接受率、逃逸缺陷、合并冲突）并持续改进

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: Agentic-Agile Development bridges Agile process values with the capabilities of AI coding agents. It is a methodolo
> L43: The `platform-adapters/` directory provides a three-layer architecture that separates agent-tool conventions, issue

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/agentic-agile-template 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 100 --> 109
    line [101, 102, 103, 104, 106, 107, 108, 108]
```

2026-11-24 101 → 2026-12-23 108（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `44bab06c1fae` · [字段定义](../../DATASET.md)*
