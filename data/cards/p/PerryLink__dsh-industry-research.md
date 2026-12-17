# PerryLink/dsh-industry-research

⭐ 231 · TypeScript · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/PerryLink/dsh-industry-research) · [官网](https://www.npmjs.com/package/dsh-industry-research) · 个人维护 · 中文 README

**DeepSeek Harness 的行业/公司研究领域包插件**

面向 DeepSeek Harness 的社区插件，把行业研究拆成可回放流水线：industry_map 建产业链结构图、industry_track 跟踪公开源政策要闻、company_scan 生成公司速览卡、industry_report 组装报告；另含两个中英方法论技能。每个数值必须带 sourceRef 来源与日期，缺口为显式槽位；产物经 SHA-256 版本账本校验，报告走封存引擎或内置降级路径。只读公开源，不接交易、不预测价格、不构成投资建议。经 dsh plugin 命令或 DSH Desktop 市场安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四个工作区工具：产业链图、政策/要闻时间线、公司速览卡、可核查报告
- 带值指标必须带 sourceRef 来源与日期，缺口为显式槽位
- versions.jsonl 版本账本逐份 sha256 校验，不一致响亮失败
- 两个中/英双版本方法论技能随包提供

## 适用场景

- 为某行业建立带来源引用的产业链结构图与缺口清单
- 持续跟踪公开源政策与行业要闻并留快照证据
- 从工作区数据文件生成公司研究速览卡
- 组装每条结论可回溯证据的可核查行业报告

## 场景标签

`工作流自动化` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的行业/公司研究领域包：四个工作区工具 + 两个方法论技能，只读公开源，只做研究支持。
> L44: `dsh-industry-research` 把行业研究拆成一条可回放的流水线：先建产业链结构图，再跟踪公开源政策与要闻，然后扫描公司出速览卡，最后组装成可核查报告。每个带值的指标必须带 `sourceRef`，每个缺口是显式槽

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-industry-research 星数(近 9 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-22", "2026-11-25", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-17"]
    y-axis "stars" 223 --> 232
    line [224, 225, 226, 227, 228, 229, 230, 231, 231]
```

2026-11-18 224 → 2026-12-17 231（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9ac33d039c47` · [字段定义](../../DATASET.md)*
