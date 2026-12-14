# PerryLink/dsh-industry-research

⭐ 230 · TypeScript · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/PerryLink/dsh-industry-research) · [官网](https://www.npmjs.com/package/dsh-industry-research) · 个人维护 · 中文 README

**DeepSeek Harness 行业研究插件：产出带来源的可核查报告**

面向 DeepSeek Harness 的社区插件，提供四个工作区工具（industry_map 建产业链结构图、industry_track 跟踪公开源政策要闻、company_scan 生成公司速览卡、industry_report 组装报告）与两个中文方法论技能。每个带值指标强制带 sourceRef 与日期，缺口为显式槽位；产物落盘写入 versions.jsonl 版本账本并做 SHA-256 校验。只读公开源，不接交易、不预测价格，不使用付费或需登录数据源。v1 只读文本格式，不解析 PDF；缺 ctx.web/researchReport 时响亮失败或走标注降级路径。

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

- 四工具流水线：产业链图→政策时间线→公司速览卡→可核查报告
- 证据登记簿逐份 SHA-256 溯源，versions.jsonl 账本读取时校验哈希
- 确定性交付契约校验，不通过即响亮失败，绝不交付半成品
- 封存（sealHash + 逐 claim 结论）与内置降级两条交付路径

## 适用场景

- 对某行业建立带来源标注的产业链结构与缺口清单
- 跟踪特定行业的公开政策与要闻并留存快照溯源
- 批量生成公司研究速览卡并汇编成研究报告
- 研究流程需要每条结论可回放、可审计的场景

## 场景标签

`科研工具` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的行业/公司研究领域包：四个工作区工具 + 两个方法论技能，只读公开源，只做研究支持。
> L40: `dsh-industry-research` 把行业研究拆成一条可回放的流水线：先建产业链结构图，再跟踪公开源政策与要闻，然后扫描公司出速览卡，最后组装成可核查报告。每个带值的指标必须带 `sourceRef`，每个缺口是显式槽
> L92: - **两个方法论技能** —— `industry-research-method`（产业链拆分、供需框架、口径纪律、缺口声明纪律）与 `company-research-method`（公司研究框架、公开源清单、合规话术）。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-industry-research 星数(近 10 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-25", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-14"]
    y-axis "stars" 218 --> 231
    line [220, 219, 224, 225, 226, 227, 228, 229, 230, 230]
```

2026-11-15 220 → 2026-12-14 230（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `be2b4bba785a` · [字段定义](../../DATASET.md)*
