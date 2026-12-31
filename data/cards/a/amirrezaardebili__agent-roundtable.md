# amirrezaardebili/agent-roundtable

⭐ 4 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/amirrezaardebili/agent-roundtable) · 个人维护

**给开发者的多角色决策评审工具包：改代码前收集专家意见**

本地优先、只读的技术与产品决策评审工具包：提供 222 个角色定义与 20 个工作流技能，由主持人协调多个独立专家视角，比较备选方案、识别风险与证据缺口。安装方式包括 Codex 社区插件、项目级安装脚本（Python 3.11+），以及面向 Claude Code、Gemini CLI、Cursor 等 11 类宿主的导出脚本。可生成本地离线工作区（支持 5 种语言含 RTL）与私有报告 JSON。本身不自动执行或发起项目，不自动调用模型，实际评审需在受信宿主会话中进行并消耗模型 token。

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

- 222 个角色定义与 20 个工作流技能，按预设团队（创业/功能/文案/负载）组织
- 支持 Codex 插件安装与 11 类宿主的便携导出（Claude Code、Gemini CLI、Cursor 等）
- 本地离线工作区与静态报告渲染器，支持 en/fa/ar/zh-CN/hi 五种语言
- 只读设计：不自动执行、不自动发请求、不安装依赖或注册 MCP

## 适用场景

- 在改动代码前让多角色评审技术方案的备选与风险
- 评估软件创业点子的可行性与预算假设
- 检查功能文案、验收标准与上线守门条件

## 场景标签

`多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Make better technical and product decisions before changing code.** Agent Roundtable is a local-first, read-only d
> L58: |Skills or role files for Claude Code, Gemini CLI, Cursor, Grok, Antigravity, Copilot, OpenCode|Portable host expor
> L62: **Host ≠ provider.** A host loads skills and may dispatch independent agents; an external provider supplies an opti

## 星数曲线

```mermaid
xychart-beta
    title "amirrezaardebili/agent-roundtable 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-26 3 → 2026-12-31 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `904439f42821` · [字段定义](../../DATASET.md)*
