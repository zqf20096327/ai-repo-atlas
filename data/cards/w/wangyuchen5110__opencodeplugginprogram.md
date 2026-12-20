# wangyuchen5110/opencodeplugginprogram

⭐ 70 · JavaScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/wangyuchen5110/opencodeplugginprogram) · [官网](https://github.com/marketplace/actions/skills-doctor) · 个人维护 · 中文 README

**审计 agent 技能隐藏 token 成本并给出削减计划的本地 CLI 工具**

面向使用 agent skills 的开发者：测量每个技能的 description 在每步注入系统提示造成的 token 开销，检测预算超支、被遮蔽的重复定义、失效引用、无效 frontmatter 等问题，并生成保留路由句、优先隐藏冗余技能的削减计划。单遍运行、结果确定，可在 CI diff。以 CLI、OpenCode 插件（1.x/2.x/Desktop）、MCP 服务器、GitHub Action 四种形态提供；100% 本地运行，无遥测、无账户、无上传，需 Node ≥ 20，MIT 许可。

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

- 量化每步技能描述 token 成本并给出削减计划
- 检测 shadowed 重复、目录冲突、失效引用与无效 frontmatter
- CLI、OpenCode 插件、MCP 服务器、GitHub Action 多形态运行
- 100% 本地运行，无遥测，报告确定性可 diff

## 适用场景

- 装了大量 agent 技能后想知道每步多花了多少 token
- 在 CI 中对技能定义做 lint 与预算门禁
- 清理多个 agent 工具下重复或失效的技能条目

## 场景标签

 · 领域:开发者工具/LLM 基础设施

## 证据(README 行号)

> L26: Every agent skill with a `description` is injected into the system prompt on **every single step**. On a real machi
> L41: |**Find**|token budget, shadowed duplicates, flat/dir collisions, long descriptions, oversized bodies, broken refer
> L45: |**Run it**|CLI · OpenCode plugin (1.x/2.x/Desktop) · MCP server · DeepSeek Harness skill|

## 星数曲线

```mermaid
xychart-beta
    title "wangyuchen5110/opencodeplugginprogram 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-27", "2026-11-28", "2026-12-20"]
    y-axis "stars" 0 --> 76
    line [3, 67, 70, 70]
```

2026-11-21 3 → 2026-12-20 70（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0d5465d80284` · [字段定义](../../DATASET.md)*
