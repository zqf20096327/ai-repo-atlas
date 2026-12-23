# PerryLink/dsh-industry-research

⭐ 231 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PerryLink/dsh-industry-research) · [官网](https://www.npmjs.com/package/dsh-industry-research) · 组织维护 · 中文 README

**DeepSeek Harness 的行业与公司研究领域包插件**

面向 DeepSeek Harness 的社区研究领域包，提供 5 个工作区工具（industry_source/industry_map/industry_track/company_scan/industry_report）与两套中英双语方法论技能，将行业研究拆为登记来源、构建产业链图、跟踪政策要闻、扫描公司生成卡片、组装报告的流水线。核心机制是可审计的证据链：带值指标必须绑定 sourceRef，来源记 SHA-256 哈希，落盘经 versions.jsonl 版本账本校验，缺口显式保留槽位。仅读公开来源，声明不构成投资建议，不解析 PDF。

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

- 5 个工具：来源登记、产业链建图、政策/要闻跟踪、公司扫描、可核查报告
- 每个带值指标必须绑定 sourceRef，来源带 SHA-256，versions.jsonl 记录版本哈希
- 双出海口：挂载 ctx.researchReport 时封存，缺席时 builtin-fallback 降级并如实标注
- 支持离线模式、来源白/黑名单与批量并行公司扫描

## 适用场景

- 为某个行业构建带上游/中游/下游节点与来源引用的产业链结构图
- 持续跟踪公开政策与行业要闻并合并进版本化时间线
- 批量扫描公司资料生成研究速览卡并组装可核查报告

## 场景标签

`工作流自动化` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的行业与公司研究领域包：提供 5 个工作区工具、2 套中英双语方法论技能与追加式版本账本 `versions.jsonl`。任何带值的指标都必须绑定已登记的 `sourceRef`，无值槽位
> L29: `dsh-industry-research` 把行业研究拆成一条可回放的流水线：先登记来源并构建产业链结构图，再跟踪公开源政策与要闻，然后扫描公司生成速览卡，最后组装成可核查报告。每个带值的指标必须带 `sourceRef`，每
> L210: |Harness|DeepSeek Harness `>=0.2.2-0 <0.4.0-0`（最近核验 `dsh-v0.3.0-rc.4`，2026-12-18）|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-industry-research 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-23"]
    y-axis "stars" 225 --> 232
    line [226, 227, 228, 229, 230, 231, 231]
```

2026-11-24 226 → 2026-12-23 231（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `70d4e54ea15d` · [字段定义](../../DATASET.md)*
