# sahilypatel/anti-slop

⭐ 8 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/sahilypatel/anti-slop) · 个人维护

**给编码 agent 用的设计手册，避免生成同质化落地页**

由一份 markdown 文件（ANTI-SLOP.md 与配套参考文件）构成的编码 agent 设计指引：内含基于 519 个网站、4046 个区块提取的设计基准数据、八步设计流程、10 种签名手法、68 项 Slop Index 检查表与 14 项评审协议，用于指导 Claude、Cursor、Codex 等编码 agent 生成落地页时拒绝 AI 默认样式。附带两个 Node 工具（slop-check 与 side-by-side）用于检测与对比页面，并提供 Cursor 规则、Claude skill、AGENTS.md 等多种接入方式。README 明确说明盲测样本仅一名评审者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 519 网站、34 类别、4046 区块提取的量化设计基准
- 68 项 Slop Index 检查表与 14 项评审协议
- tools/slop-check.mjs 用无头浏览器统计页面机械特征
- 提供 Cursor 规则、Claude Code skill、AGENTS.md 多种接入方式

## 适用场景

- 让编码 agent 生成落地页时避免模板化样式
- 用 slop-check 工具检测已有页面的默认化特征
- 将设计流程规则接入团队 AGENTS.md 或 Cursor 规则

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: `ANTI-SLOP.md` is a design operating manual for Claude, Cursor, Codex, or any coding agent. It doesn't hand the mode
> L113: **`ANTI-SLOP.md`** (the core, ~450 lines; the agent reads all of it):
> L119: |**The process**|Eight mandatory steps from brief to critique.|

## 星数曲线

```mermaid
xychart-beta
    title "sahilypatel/anti-slop 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-12"]
    y-axis "stars" 5 --> 9
    line [6, 8, 8]
```

2026-12-06 6 → 2026-12-12 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b456f88bfe77` · [字段定义](../../DATASET.md)*
