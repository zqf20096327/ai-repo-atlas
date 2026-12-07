# PerryLink/dsh-industry-research

⭐ 229 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/PerryLink/dsh-industry-research) · [官网](https://www.npmjs.com/package/dsh-industry-research) · 个人维护 · 中文 README

**DeepSeek Harness 的行业/公司研究领域包插件，产出可核查报告**

面向 DeepSeek Harness 的社区插件，把行业研究拆成四步流水线：industry_map 建产业链图、industry_track 跟踪公开源政策要闻、company_scan 生成公司速览卡、industry_report 组装报告。每个带值指标必须带 sourceRef 与日期，缺口为显式槽位；产物落盘写入 versions.jsonl 账本并做 SHA-256 校验，报告走封存引擎或内置降级路径。全部为本地确定性计算，不调用模型，v1 不解析 PDF，随包技能仅有中文版。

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

- 四个工作区工具：产业链图、政策/要闻时间线、公司速览卡、可核查报告
- 交付契约校验：无来源数值即响亮失败，绝不交付半成品
- versions.jsonl 版本账本，读取时校验 SHA-256 哈希
- 缺 ctx.web/ctx.researchReport 时响亮失败或如实标注降级

## 适用场景

- 为某个行业搭建带来源标注的产业链结构图
- 按主题跟踪公开源政策与要闻并保留快照哈希
- 批量扫描公司生成带 asOf 与来源的速览卡
- 组装每个数字可回溯来源的研究报告

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的行业/公司研究领域包：四个工作区工具 + 两个方法论技能，只读公开源，只做研究支持。
> L40: `dsh-industry-research` 把行业研究拆成一条可回放的流水线：先建产业链结构图，再跟踪公开源政策与要闻，然后扫描公司出速览卡，最后组装成可核查报告。每个带值的指标必须带 `sourceRef`，每个缺口是显式槽
> L232: 全是本地确定性计算：读写 Markdown/JSON、算 SHA-256、校验结构，不调用模型。联网只发生在 `industry_track`（以及 `industry_map` / `company_scan` 的 web 辅

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-industry-research 星数(近 12 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-25", "2026-12-03", "2026-12-07"]
    y-axis "stars" 212 --> 230
    line [213, 217, 218, 219, 220, 219, 224, 225, 226, 227, 228, 229]
```

2026-11-07 213 → 2026-12-07 229（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `4d96f9cce3f5` · [字段定义](../../DATASET.md)*
