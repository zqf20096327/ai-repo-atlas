# drobins25/craft

⭐ 74 · Shell · MIT · 推送 2026-11-29 · [GitHub](https://github.com/drobins25/craft) · [官网](https://darinbuilds.com/projects/craft-platform) · 个人维护

**Claude Code 插件：先问产品问题，再规划、构建并测试功能**

面向使用 Claude Code 的开发者：插件通过 conductor/muse 等智能体与 /craft 系列命令，将功能从规划、构建到测试推进，写入代码前默认只读，Write/Edit 工具需用户打开通道才放行。核心机制包括 Write Gate 写入门控、决策记忆、Taste Engine 口味沉淀，以及 mockup 漏斗（三个 HTML 方案在浏览器收敛）和 annotate（在打开的页面上打点提修改意见），批准的改动可回写代码。提供 notebook 跨会话项目记忆与仪表盘。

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

- Write Gate：代码库默认只读，Claude 的 Write/Edit 工具需经 story/fix/tweak 通道解锁
- mockup 漏斗：生成三个 HTML 方案，用自然语言反应收敛，验收值写入 tokens.yaml
- annotate：在已打开页面 COMMENT MODE 打点，改动实时落到页面上且不写文件
- notebook 跨会话记录想法/待办/项目事实，口味偏好跨功能延续

## 适用场景

- 在浏览器里通过打点评论直接调整页面视觉并回写到代码
- 让插件先把产品问题问清楚再规划功能实现
- 把已认可的设计决策和口味自动带入后续构建与校验

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L25: Craft is a Claude Code plugin that asks you the product questions and works out the technical ones. Features get pl
> L27: Claude's Write and Edit tools stay gated until you open a channel: a planned story, an investigated fix, a live twe
> L32: claude plugin marketplace add drobins25/craft

## 星数曲线

```mermaid
xychart-beta
    title "drobins25/craft 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-19", "2026-12-01"]
    y-axis "stars" 68 --> 75
    line [69, 70, 69, 73, 74, 74]
```

2026-10-29 69 → 2026-12-01 74（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `dc053fc1fa55` · [字段定义](../../DATASET.md)*
