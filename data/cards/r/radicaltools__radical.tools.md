# radicaltools/radical.tools

⭐ 141 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/radicaltools/radical.tools) · [官网](https://radical.tools) · 组织维护

**给软件团队的单一活模型架构工作室：C4、决策与治理合一**

开源架构设计工作室，把 C4 模型、领域模型、决策（ADR）、需求（EARS）、适应度函数与场景放在同一模型中，图只是模型视图。提供浏览器版（无需安装与账号）、桌面安装包与 VS Code 扩展；Radical Forge 从系统描述分阶段生成模型，Radical Crucible 随机执行动作检验模型规则，radical check 在 CI 中核对代码与模型的一致性；AI 助手与 Forge 可调用 OpenAI/Anthropic/Gemini/Ollama 生成与修改图。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- C4、决策、需求与适应度函数存于同一模型，八种视图从模型读取
- MCP 服务器让编码代理读写模型，radical check 在 CI 报告代码与模型分歧
- AI 助手与 Forge 支持 OpenAI/Anthropic/Gemini/Ollama（含本地模型）
- 提供浏览器版、macOS/Windows/Linux 桌面安装包与 VS Code 扩展

## 适用场景

- 用 C4 与领域模型为系统建立并维护单一活模型
- 把治理标准做成 concern pack，让未决事项在模型中显式暴露
- 让编码代理通过 MCP 读写架构模型，并在 CI 校验代码是否偏离模型
- 从已有代码仓库提取事实生成初始 C4 模型

## 场景标签

 · 领域:软件工程/架构设计与治理

## 证据(README 行号)

> L3: **Open-source architecture studio: one living model of your system, for your team and your coding agents.**
> L29: - **From a paragraph to a model.** Radical Forge turns a system description into requirements, a domain model, fitn
> L31: - **Your coding agents follow it.** The MCP server lets Claude Code, Codex or Cursor read and edit the model, and `

## 星数曲线

```mermaid
xychart-beta
    title "radicaltools/radical.tools 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 0 --> 154
    line [10, 11, 12, 137, 139, 141, 141]
```

2026-12-10 10 → 2026-12-24 141（+131）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5caabdecf3ad` · [字段定义](../../DATASET.md)*
