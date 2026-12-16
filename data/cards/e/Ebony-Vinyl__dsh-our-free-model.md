# Ebony-Vinyl/dsh-our-free-model

⭐ 98,558 · JavaScript · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/Ebony-Vinyl/dsh-our-free-model) · 个人维护 · 中文 README

**给 dsh 及本地工具接入免费模型渠道的本地网关插件**

OFM 以 DSH 插件、Windows/macOS 桌面版和独立本地服务三种形态运行，在本机管理模型渠道与账号、记录用量，并通过兼容 OpenAI 的本地 API（Chat Completions、Responses、Anthropic Messages 三种线协议）让多个工具共用同一份配置。免费车道直连 OpenCode 与 Kilo 公共网关无需账号，另有十个账号渠道、EAC 授权渠道和内置 77 家提供商的聚合渠道；支持 reasoning_effort 档位、tool_result 重写省 token、combo 降级链与插件中心。免费额度由上游单方面提供，可能限流、收费或下线。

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

- 本地网关提供 Chat Completions、Responses 与 Anthropic Messages 三种线协议
- 免费车道（OpenCode、Kilo）无需账号或 API Key
- 聚合渠道内置 77 家提供商，写入 Key 后统一管理
- combo 路由链在失败时自动降级到下一环

## 适用场景

- 在 dsh 的模型选择器里直接切换免费模型
- 让本机多个开发工具共用一套模型渠道配置
- 用自有 API Key 聚合管理 77 家提供商
- 查看 Token 用量、速度与请求明细看板

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L57: OFM 可以在本机管理模型和账号、查看用量，并通过兼容 OpenAI 的 API 让多个工具共用同一套配置。桌面版和独立服务都能脱离 DeepSeek Harness（DSH）运行。
> L75: |让本机其它工具复用|本地网关提供 Chat Completions、Responses 与 Anthropic Messages 三种线协议|

## 星数曲线

```mermaid
xychart-beta
    title "Ebony-Vinyl/dsh-our-free-model 星数(近 25 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 75139 --> 100687
    line [77268, 78495, 79756, 80953, 82059, 83055, 83918, 85063, 87074, 88142, 89087, 90613, 91569, 92655, 93521, 94190, 94780, 95248, 95708, 96526, 96992, 97378, 97731, 98029, 98558]
```

2026-11-16 77,268 → 2026-12-16 98,558（+21,290）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `b99b2d0aa672` · [字段定义](../../DATASET.md)*
