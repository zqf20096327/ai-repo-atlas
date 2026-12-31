# PerryLink/dsh-industry-research

⭐ 233 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/PerryLink/dsh-industry-research) · [官网](https://www.npmjs.com/package/dsh-industry-research) · 个人维护 · 中文 README

**面向 DeepSeek Harness 的行业与公司研究领域包，产出可溯源研究报告**

以 DeepSeek Harness 插件形式提供的行业研究工具集：包含 industry_source、industry_map、industry_track、company_scan、industry_report 共 5 个工作区工具，以及中英双语方法论技能。核心机制是证据链约束——任何带值指标必须绑定带 SHA-256 哈希的已登记来源，缺口以显式槽位保留，所有产物经 versions.jsonl 记录哈希账本。核心计算为本地确定性读写，不额外调用模型，联网仅经宿主 ctx.web 抓取公开来源；声明仅供研究，不构成投资建议。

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

- 5 个工具覆盖来源登记、产业链建图、政策跟踪、公司扫描与报告组装
- 带值指标强制绑定 SHA-256 来源引用，无值槽位显式保留为缺口
- versions.jsonl 版本账本对每次落盘计算校验哈希
- 缺少可选宿主能力时响亮报错或显式标注 builtin-fallback 降级

## 适用场景

- 为行业研究建立带来源与日期的证据链和产业链结构图
- 跟踪公开源政策与要闻并版本化合并时间线
- 扫描公司资料生成结构化速览卡
- 组装可核查的研究报告并声明数据缺口

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的行业与公司研究领域包：提供 5 个工作区工具、2 套中英双语方法论技能与追加式版本账本 `versions.jsonl`。任何带值的指标都必须绑定已登记的 `sourceRef`，无值槽位
> L35: `dsh-industry-research` 把行业研究拆成一条可回放的流水线：先登记来源并构建产业链结构图，再跟踪公开源政策与要闻，然后扫描公司生成速览卡，最后组装成可核查报告。每个带值的指标必须带 `sourceRef`，每

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-industry-research 星数(近 8 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-24", "2026-12-28", "2026-12-31"]
    y-axis "stars" 226 --> 234
    line [227, 228, 229, 230, 231, 232, 233, 233]
```

2026-12-01 227 → 2026-12-31 233（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `a9232497dc64` · [字段定义](../../DATASET.md)*
