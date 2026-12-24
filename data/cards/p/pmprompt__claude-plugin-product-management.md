# pmprompt/claude-plugin-product-management

⭐ 61 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/pmprompt/claude-plugin-product-management) · [官网](https://pmprompt.com/claude-product-management-plugin) · 组织维护

**面向产品经理的 Claude/Codex 技能插件：生成 PRD 与规格评审**

打包为 Claude Code/Cowork/Codex 插件的产品管理技能集，安装后在 pmprompt 命名空间下提供 30 余个技能命令，覆盖 PRD 撰写、用户故事生成、JTBD、RICE 优先级排序、A/B 测试设计、竞品分析、定价包装、OKR 等方法框架；review-spec 技能读取 brief、ticket 或原型，标记缺口与冲突并给出 Ready/Blocked 判定，评审无需账号或接入 tracker。仓库含发布工作流与人审评测集。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- review-spec 对 PRD/ticket/原型做缺口与冲突评审，输出 Ready/Blocked 判定
- 30+ 产品管理技能命令（prd-writer、jobs-to-be-done、RICE、A/B 设计等）
- 同时支持 Claude Code、Cowork、Codex 插件体系及 Skills CLI 安装
- 附人类评审评测集（每技能至少一个用例）与清单校验脚本

## 适用场景

- 把零散的功能想法整理成可交付的 PRD 与验收标准
- 需求进入开发前评审 ticket 与原型间的缺口和冲突
- 用 JTBD、RICE、Shape Up 等框架做发现与优先级分析
- 起草干系人更新与定价/增长策略文档

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: A free, open-source product management plugin for Claude Code, Cowork, and Codex.
> L111: |review-spec|Reviews a PRD, brief, ticket, or prototype for gaps and conflicts that could change what engineering 

## 星数曲线

```mermaid
xychart-beta
    title "pmprompt/claude-plugin-product-management 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-03", "2026-12-24"]
    y-axis "stars" 58 --> 62
    line [59, 60, 61, 61]
```

2026-11-25 59 → 2026-12-24 61（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `1fd5acc2dcb8` · [字段定义](../../DATASET.md)*
