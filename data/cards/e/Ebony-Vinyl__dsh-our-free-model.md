# Ebony-Vinyl/dsh-our-free-model

⭐ 98,029 · JavaScript · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/Ebony-Vinyl/dsh-our-free-model) · 个人维护 · 中文 README

**dsh 的免费模型 provider 插件：免 Key 使用多渠道模型**

dsh-our-free-model 是 DeepSeek Harness（dsh）的模型 provider 插件，在模型选择器中追加免费车道（OpenCode 免密网关、Kilo 公共网关）、十个账号渠道与 77 家提供商的聚合渠道，无需登录或 API Key 即可使用部分模型。支持 reasoning_effort 下发、combo 降级链、本地网关（Chat Completions/Responses/Anthropic Messages 三种协议）与用量看板。纯挂载运行，零依赖；README 声明免费额度由上游提供，可能限流或下线，且 prompt 可能被上游记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 18,11 位贡献者
- 涨星:近 1 天 **+2,787**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 23,786(24 个 release)
- 平台:— · 协议:OPENAI-API / OLLAMA

## 能力要点

- 免费车道经 OpenCode 免密网关与 Kilo 公共网关，无需账号或 API Key
- 本地网关提供 Chat Completions、Responses 与 Anthropic Messages 三种线协议
- 多模型串成 combo 降级链，正文前失败静默切换
- 聚合渠道内置 77 家提供商，写入 Key 后进入统一模型清单

## 适用场景

- 在不注册账号的情况下在 dsh 里直接调用免费模型
- 把已有账号渠道与自购 Key 的模型整合到同一模型选择器
- 为本机其它工具提供 OpenAI 兼容的本地转发端口

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L66: dsh-our-free-model 是 DeepSeek Harness（dsh）的一个模型 provider 插件。装上之后，输入框的模型选择器里会多出几组模型，其中免费车道不需要账号、Key 或后台配额。
> L80: |让本机其它工具复用|本地网关提供 Chat Completions、Responses 与 Anthropic Messages 三种线协议|

## 星数曲线

```mermaid
xychart-beta
    title "Ebony-Vinyl/dsh-our-free-model 星数(近 25 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 71887 --> 100080
    line [74236, 75665, 77268, 78495, 79756, 80953, 82059, 83055, 83918, 85063, 87074, 88142, 89087, 90613, 91569, 92655, 93521, 94190, 94780, 95248, 95708, 96526, 96992, 97378, 97731]
```

2026-11-14 74,236 → 2026-12-14 97,731（+23,495）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `3456a3aa528b` · [字段定义](../../DATASET.md)*
