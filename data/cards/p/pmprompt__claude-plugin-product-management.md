# pmprompt/claude-plugin-product-management

⭐ 61 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/pmprompt/claude-plugin-product-management) · [官网](https://pmprompt.com/claude-product-management-plugin) · 组织维护

**为产品经理提供 PRD、优先级、发布等 PM 技能的 Claude 插件**

面向产品经理的开源插件/技能包，安装后在 Claude Code、Cowork、Codex、ChatGPT 中以 pmprompt 命名空间提供约 30 个技能命令，覆盖 PRD 撰写、用户故事生成、RICE 优先级评分、路线图更新、发布计划、A/B 测试设计、指标复盘、会议纪要综合等场景。技能不依赖连接器即可运行，可选接入 Linear/Jira/Notion/Figma 等 MCP 连接器读取真实工作数据；声明无服务器、无遥测、无代码执行。安装途径含 Claude 插件市场、Skills CLI（npx）、发布 ZIP 及 git clone 本地加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 30 个 PM 技能：PRD、JTBD、RICE、OKR、发布计划、A/B 测试设计等
- review-spec 技能对 brief/工单/原型做缺口审查并输出 Ready/Blocked 结论
- 可选 MCP 连接器接入 Linear、Jira、Notion、Figma 等工具读取上下文
- 支持 Claude Code/Cowork、Codex CLI 与 ChatGPT 桌面端多种安装方式

## 适用场景

- 把零散的功能想法整理成可交付评审的 PRD 和验收标准
- 上线前审查工单与原型的一致性，标记未决事项
- 用 RICE 给功能需求打分排序，规划路线图和迭代
- 把会议记录综合成带负责人和日期的行动项

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: A free, open-source product management plugin for Claude Code, Cowork, Codex, and ChatGPT.
> L29: Once installed, these skills show up under the `pmprompt` namespace:
> L42: /plugin install pmprompt --marketplace pmprompt/claude-plugin-product-management

## 星数曲线

```mermaid
xychart-beta
    title "pmprompt/claude-plugin-product-management 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-03", "2026-12-25"]
    y-axis "stars" 58 --> 62
    line [59, 60, 61, 61]
```

2026-11-26 59 → 2026-12-25 61（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6c8bed0db9dc` · [字段定义](../../DATASET.md)*
