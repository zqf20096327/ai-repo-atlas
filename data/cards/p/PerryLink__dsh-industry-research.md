# PerryLink/dsh-industry-research

⭐ 233 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/PerryLink/dsh-industry-research) · [官网](https://www.npmjs.com/package/dsh-industry-research) · 个人维护 · 中文 README

**面向 DeepSeek Harness 的行业与公司研究领域包插件**

以 DeepSeek Harness 插件形式分发，把行业研究拆为流水线：登记来源（industry_source）→ 产业链建图（industry_map）→ 政策要闻跟踪（industry_track）→ 公司速览卡（company_scan）→ 可核查报告（industry_report）。每个带值指标必须绑定 sourceRef，无值槽位显式保留为缺口；来源逐份计算 SHA-256，versions.jsonl 记录每次落盘哈希。核心计算为本地确定性读写，不额外调用模型；仅读公开来源与工作区数据，声明仅供研究。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个工作区工具：来源登记、产业链建图、要闻跟踪、公司扫描、报告输出
- 带值指标强制绑定 sourceRef，缺口显式声明，来源附 SHA-256 哈希
- versions.jsonl 版本账本校验每次落盘，报告走封存引擎或 builtin-fallback 降级
- 中英双语方法论技能，offline 模式下完全离线

## 适用场景

- 为行业研究建立带来源标注的产业链结构图与缺口清单
- 跟踪公开源政策与要闻并版本化合并进时间线
- 批量扫描公司资料生成研究速览卡
- 组装每个数字带出处与日期的可核查研究报告

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的行业与公司研究领域包：提供 5 个工作区工具、2 套中英双语方法论技能与追加式版本账本 `versions.jsonl`。任何带值的指标都必须绑定已登记的 `sourceRef`，无值槽位
> L74: |挂载组件|5 个工具（`industry_map`、`industry_track`、`industry_source`、`company_scan`、`industry_report`）、2 个双语方法论技能、`ctx.ind
> L213: |Harness|DeepSeek Harness `>=0.4.0-alpha.1 <0.5.0-0`（最近核验 `dsh-v0.4.0-alpha.1`，2026-12-24）|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-industry-research 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-24", "2026-12-27"]
    y-axis "stars" 226 --> 233
    line [227, 228, 229, 230, 231, 232, 232]
```

2026-11-28 227 → 2026-12-27 232（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1dcf954c39c2` · [字段定义](../../DATASET.md)*
