# anthropics/life-sciences

⭐ 704 · Python · 推送 2026-12-22 · [GitHub](https://github.com/anthropics/life-sciences) · 组织维护

**为生命科学研究者提供 Claude Code 技能插件市场**

Anthropic 维护的生命科学技能市场仓库，长期托管 marketplace.json 清单，为 Claude Code 提供面向生命科学研究的领域技能插件。用户通过 /plugin marketplace add 命令接入后可安装技能，包括临床试验方案生成、科学选题框架（基于 Cell 2024 方法论）、临床试验达标概率预测与从头设计蛋白结合剂的计算验证。仓库已重新聚焦于技能，不再携带 MCP 连接器插件，部分技能已被移除。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 /plugin marketplace add 接入 Claude Code 插件市场
- 4 个生命科学领域技能：临床试验方案、选题框架、试验预测、蛋白结合剂验证
- 仓库长期仅托管 marketplace.json，不含 MCP 服务器

## 适用场景

- 生成符合 FDA/NIH 规范的临床试验方案文档
- 对注册临床试验的达标概率进行估算并获取引用报告
- 验证从头设计的蛋白结合剂并输出计算预测档案

## 场景标签

`科研工具` `精选清单` · 领域:学习与行业

## 证据(README 行号)

> L3: This marketplace provides skills for life sciences research. Skills are domain-specific workflows that extend Claude
> L44: This repository has been refocused on skills, so it no longer carries MCP connector plugins. If you installed one, 

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/life-sciences 星数(近 23 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 656 --> 708
    line [660, 664, 666, 670, 673, 675, 676, 677, 678, 677, 679, 682, 683, 685, 688, 692, 695, 694, 700, 702, 703, 704, 704]
```

2026-11-30 660 → 2026-12-29 704（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `cfc03658c8fd` · [字段定义](../../DATASET.md)*
