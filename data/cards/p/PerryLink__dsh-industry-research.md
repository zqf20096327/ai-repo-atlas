# PerryLink/dsh-industry-research

⭐ 230 · TypeScript · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/PerryLink/dsh-industry-research) · [官网](https://www.npmjs.com/package/dsh-industry-research) · 个人维护 · 中文 README

**面向 DeepSeek Harness 的行业/公司研究领域包插件**

为 DeepSeek Harness 提供行业与公司研究能力的社区插件：四个工作区工具（industry_map 产业链图、industry_track 政策/要闻跟踪、company_scan 公司速览卡、industry_report 可核查报告）加两个方法论技能。每个带值指标强制 sourceRef 与日期，缺口为显式槽位；证据登记带 SHA-256，落盘写入 versions.jsonl 版本账本并在读取时校验哈希；报告经交付契约校验，支持封存引擎或内置降级路径。只读公开源，不接交易、不预测价格、不解析 PDF（v1）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四工具流水线：产业链图→政策/要闻跟踪→公司速览卡→可核查报告
- 证据链机制：sourceRef+asOf 强制、SHA-256 溯源哈希、versions.jsonl 账本校验
- 确定性交付契约校验与降级路径（builtin-fallback 时 claims 标记 unverified）
- 缺 ctx.web/ctx.researchReport/ctx.jobs 时响亮失败或如实降级，不静默

## 适用场景

- 为某行业搭建上中下游产业链结构图并登记带来源的指标
- 按主题跟踪公开源政策与行业要闻并留存带哈希的快照
- 批量扫描公司数据文件生成带出处的速览卡
- 组装带正反方视角且缺口如实声明的行业研究报告

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的行业/公司研究领域包：四个工作区工具 + 两个方法论技能，只读公开源，只做研究支持。
> L40: `dsh-industry-research` 把行业研究拆成一条可回放的流水线：先建产业链结构图，再跟踪公开源政策与要闻，然后扫描公司出速览卡，最后组装成可核查报告。每个带值的指标必须带 `sourceRef`，每个缺口是显式槽
> L92: - **两个方法论技能** —— `industry-research-method`（产业链拆分、供需框架、口径纪律、缺口声明纪律）与 `company-research-method`（公司研究框架、公开源清单、合规话术）。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-industry-research 星数(近 11 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-25", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-13"]
    y-axis "stars" 218 --> 231
    line [219, 220, 219, 224, 225, 226, 227, 228, 229, 230, 230]
```

2026-11-14 219 → 2026-12-13 230（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `b08130271cc5` · [字段定义](../../DATASET.md)*
