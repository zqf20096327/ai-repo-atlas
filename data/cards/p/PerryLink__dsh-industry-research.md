# PerryLink/dsh-industry-research

⭐ 231 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-industry-research) · [官网](https://www.npmjs.com/package/dsh-industry-research) · 个人维护 · 中文 README

**面向 DeepSeek Harness 用户的行业/公司研究领域包插件**

作为 DeepSeek Harness 的社区插件，把行业研究拆成可回放流水线：industry_map 建产业链图、industry_track 跟踪公开源政策要闻、company_scan 生成公司速览卡、industry_report 组装可核查报告；另有 industry_source 登记来源。机制上强制每个带值指标带 sourceRef、缺口为显式槽位、产物写入 versions.jsonl 账本并校验 SHA-256、报告交付前跑确定性契约校验。只读公开源，不接交易、不预测价格，不使用付费或需登录数据源。经 dsh plugin 命令或 DSH Desktop 市场安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个工作区工具加两个中英双语方法论技能
- 每个带值指标必须带 sourceRef，缺口显式声明而非编造数字
- versions.jsonl 版本账本逐份 SHA-256 校验，不一致即响亮失败
- 报告走 ctx.researchReport 封存或内置降级路径并如实标注

## 适用场景

- 用自然语言研究某个行业的规模、增速与集中度并出带来源的报告
- 跟踪某行业的公开政策与要闻并按版本合并进时间线
- 扫描目标公司生成带日期与来源的速览卡
- 把研究证据封存为可复核报告供他人核查

## 场景标签

`工作流自动化` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的行业/公司研究领域包：四个工作区工具 + 两个方法论技能，只读公开源，只做研究支持。
> L44: `dsh-industry-research` 把行业研究拆成一条可回放的流水线：先建产业链结构图，再跟踪公开源政策与要闻，然后扫描公司出速览卡，最后组装成可核查报告。每个带值的指标必须带 `sourceRef`，每个缺口是显式槽
> L94: - **`industry_map`** —— 构建或更新产业链结构图（`chain.json`）：上/中/下游节点、边与指标槽位。带 `value` 的指标必须带 `sourceRef`；无值槽位即显式缺口。节点 `status

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-industry-research 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-20"]
    y-axis "stars" 224 --> 232
    line [225, 226, 227, 228, 229, 230, 231, 231]
```

2026-11-21 225 → 2026-12-20 231（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8de6257255e6` · [字段定义](../../DATASET.md)*
