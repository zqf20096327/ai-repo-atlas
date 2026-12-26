# PerryLink/dsh-industry-research

⭐ 232 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/PerryLink/dsh-industry-research) · [官网](https://www.npmjs.com/package/dsh-industry-research) · 组织维护 · 中文 README

**DeepSeek Harness 的行业与公司研究领域包插件**

面向 DeepSeek Harness 的社区插件，把行业研究拆成可回放流水线：登记来源并构建产业链图（industry_map）、按主题/RSS 跟踪公开政策与要闻（industry_track）、扫描公司资料生成速览卡（company_scan），最后经 industry_report 契约闸门输出可核查报告。带值指标必须绑定 sourceRef，缺口显式保留；核心计算为本地确定性读写与 SHA-256 校验，不额外调用模型；需 Node 24/26 与 DSH 0.4.x 宿主。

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

- 5 个工作区工具与 2 套中英双语方法论技能
- 带值指标强制绑定 sourceRef，缺口显式保留，versions.jsonl 记录 SHA-256 哈希
- 报告双出海口：ctx.researchReport 封存或 builtin-fallback 降级并如实标注
- offline 模式下完全离线、零遥测，仅读写工作区

## 适用场景

- 为行业研究建立带来源与日期的产业链结构图
- 跟踪公开政策与要闻并版本化合并进时间线
- 批量扫描公司资料生成研究速览卡
- 组装每个数字可溯源的研究报告

## 场景标签

`工作流自动化` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的行业与公司研究领域包：提供 5 个工作区工具、2 套中英双语方法论技能与追加式版本账本 `versions.jsonl`。任何带值的指标都必须绑定已登记的 `sourceRef`，无值槽位
> L31: `dsh-industry-research` 把行业研究拆成一条可回放的流水线：先登记来源并构建产业链结构图，再跟踪公开源政策与要闻，然后扫描公司生成速览卡，最后组装成可核查报告。每个带值的指标必须带 `sourceRef`，每
> L76: |性能与成本|核心计算全为本地确定性读写与 SHA-256 校验，不额外调用模型；联网预算受 `track.*` 与 `fetchTimeoutMs` 约束|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-industry-research 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-24", "2026-12-26"]
    y-axis "stars" 226 --> 233
    line [227, 228, 229, 230, 231, 232, 232]
```

2026-11-27 227 → 2026-12-26 232（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d0b2d484d40f` · [字段定义](../../DATASET.md)*
