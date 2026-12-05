# PerryLink/dsh-industry-research

⭐ 228 · TypeScript · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/PerryLink/dsh-industry-research) · [官网](https://www.npmjs.com/package/dsh-industry-research) · 个人维护 · 中文 README

**DeepSeek Harness 的行业/公司研究领域包：产出带来源的可核查研究报告**

面向 DeepSeek Harness 的社区插件（v0.3.29），提供四个工作区工具与两个方法论技能：industry_map 建产业链结构图、industry_track 经 ctx.web 跟踪公开源政策/要闻、company_scan 生成公司速览卡、industry_report 组装报告。核心机制是证据纪律：带值指标必须带 sourceRef，缺口写成显式槽位，产物落盘记录 SHA-256 版本账本，报告经确定性契约校验后走封存或降级路径。工具为本地确定性计算，不调用模型；仅只读公开源，明确声明不构成投资建议，v1 不解析 PDF。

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

- 四个工具覆盖产业链图、政策/要闻时间线、公司速览卡与可核查报告
- 每个带值指标必须带 sourceRef，缺口为显式槽位，无来源数字即响亮失败
- versions.jsonl 版本账本逐条记录 SHA-256，读取时校验哈希
- 交付契约校验不通过即拒绝交付，支持封存引擎与内置降级双路径

## 适用场景

- 对某行业做产业链拆解并跟踪相关政策与要闻
- 批量扫描公司生成带来源与日期的速览卡
- 组装每个数字可回溯来源的研究报告并保留证据链
- 离线模式下用本地数据文件完成公司扫描与报告组装

## 场景标签

`金融量化` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L9: 面向 DeepSeek Harness 的行业/公司研究领域包：四个工作区工具 + 两个方法论技能，只读公开源，只做研究支持。
> L87: - **`industry_map`** —— 构建或更新产业链结构图（`chain.json`）：上/中/下游节点、边与指标槽位。带 `value` 的指标必须带 `sourceRef`；无值槽位即显式缺口。节点 `status
> L232: 全是本地确定性计算：读写 Markdown/JSON、算 SHA-256、校验结构，不调用模型。联网只发生在 `industry_track`（以及 `industry_map` / `company_scan` 的 web 辅

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-industry-research 星数(近 13 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-25", "2026-12-03", "2026-12-05"]
    y-axis "stars" 212 --> 229
    line [216, 213, 217, 218, 219, 220, 219, 224, 225, 226, 227, 228, 228]
```

2026-11-02 216 → 2026-12-05 228（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `b1ba3ceb9e39` · [字段定义](../../DATASET.md)*
