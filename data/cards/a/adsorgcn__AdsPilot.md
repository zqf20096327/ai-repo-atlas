# adsorgcn/AdsPilot

⭐ 29 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/adsorgcn/AdsPilot) · [官网](https://ilang.ai) · 个人维护 · 中文 README

**供自己的 Agent 无人值守运行 SEM 与联盟广告投流的基座加插件**

把搜索广告（SEM/PPC）与广告联盟（CJ、Impact）投放能力做成基座加插件结构：主干由 iLang 写的使用方法与纯 Python 标准库脚本组成，提供 39 个 JSON/MCP 工具与 DeepSeek Harness 插件组合包 `adspilot`；对外部 API 说话的部分拆为插件（Google Ads、CJ、Impact、Cloudflare、关键词、IP 情报）。判断层按冻结的 f_v5 对 11 维向量算出 M1-M8，输出为建议而非闸门，写门控要求显式 `--apply` 与配置布尔双开关。人只在 KYC、付款、申诉三处出现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 39 个标准 JSON / MCP 工具与 DeepSeek Harness 插件组合包 `adspilot`
- iLang v5 协议实现：11 维向量 + 冻结 f_v5 计算出 M1-M8 建议
- 主干/插件解耦：主干不依赖外部服务，加平台只加目录不改主干
- 双开关写门控：显式 --apply 且配置布尔 true 才允许外部写入

## 适用场景

- 让 Claude Code/DSH 等 Agent 在自己账号上无人值守跑 Google Ads 与 CJ/Impact 投放
- 自动把联盟佣金按 gclid 与关键词对账并把转化灌回 Google Ads
- 按 SOUL 规则自动做降价、暂停、预算调整等日常投放决策

## 场景标签

`工作流自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **开源、免费。** 把整套搜索广告（SEM / PPC）与广告联盟（CJ、Impact）投放能力做成基座加插件，交给你自己的 Agent（DeepSeek Harness、Claude Code、Codex、Cursor、Open
> L13: AdsPilot 反过来，是「你的 Agent 替你干活」。仓库里没有一个要编译的程序、没有后台、没有账号系统。它是一套写给 Agent 看的使用方法，加一组只用 Python 标准库的小脚本（同时提供 39 个标准 JSON /
> L17: 能跑起来是主干保证的；跑得好不好取决于 SOUL。SOUL 是所有判断规则和阈值的集合，仓库自带一个通用默认 SOUL，本地、开源、零成本。每到要做决定的地方（选哪个 offer、要不要上线、今天加预算还是暂停、这个词要不要停、转

## 星数曲线

```mermaid
xychart-beta
    title "adsorgcn/AdsPilot 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-09", "2026-12-17", "2026-12-23"]
    y-axis "stars" 24 --> 31
    line [25, 26, 27, 28, 30, 29, 29]
```

2026-11-24 25 → 2026-12-23 29（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `dc9d34fedc83` · [字段定义](../../DATASET.md)*
