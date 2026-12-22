# PerryLink/dsh-industry-research

⭐ 231 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/PerryLink/dsh-industry-research) · [官网](https://www.npmjs.com/package/dsh-industry-research) · 个人维护 · 中文 README

**面向 DeepSeek Harness 的行业/公司研究领域包插件**

面向 DeepSeek Harness 的社区领域包，提供四个工作区工具（industry_map 产业链图、industry_track 政策/要闻跟踪、company_scan 公司速览卡、industry_report 可核查报告）与两个方法论技能。核心机制是证据链约束：带值指标必须附 sourceRef 与日期，缺口以显式槽位声明，产物落盘 versions.jsonl 账本并做 SHA-256 哈希校验。仅使用公开源，不接交易、不预测价格、不使用付费或需登录数据源。以 dsh plugin 命令安装，支持 npm 与 git 钉 commit 两种通道。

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

- 四个工具+两个方法论技能，拆解为可回放的研究流水线
- 每个数值必须带 sourceRef 与日期，缺口显式声明而非编造
- versions.jsonl 版本账本逐份 SHA-256 校验，不一致即失败
- 支持中/英双语技能与报告样板，npm 与 DSH Desktop 市场安装

## 适用场景

- 用自然语言研究某行业的规模、增速与集中度
- 跟踪公开源政策与行业要闻并留存快照证据
- 扫描公司数据文件生成带来源的速览卡
- 组装可复核、每条 claim 可溯源的研究报告

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的行业/公司研究领域包：四个工作区工具 + 两个方法论技能，只读公开源，只做研究支持。
> L44: `dsh-industry-research` 把行业研究拆成一条可回放的流水线：先建产业链结构图，再跟踪公开源政策与要闻，然后扫描公司出速览卡，最后组装成可核查报告。每个带值的指标必须带 `sourceRef`，每个缺口是显式槽
> L95: - **`industry_track`** —— 经官方 `ctx.web` 缝隙跟踪公开源政策/要闻：按主题检索、显式 `urls`、RSS/Atom `feeds`、来源主机白/黑名单、`since` 过滤、预算内快照抓取（

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-industry-research 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-16", "2026-12-22"]
    y-axis "stars" 225 --> 232
    line [226, 227, 228, 229, 230, 231, 231]
```

2026-11-23 226 → 2026-12-22 231（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `9d5958368a35` · [字段定义](../../DATASET.md)*
