# Ebony-Vinyl/dsh-our-free-model

⭐ 93,521 · JavaScript · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/Ebony-Vinyl/dsh-our-free-model) · 个人维护 · 中文 README

**给 dsh 加免费模型车道的 provider 插件，无需 API Key**

dsh-our-free-model 是 DeepSeek Harness（dsh）的模型 provider 插件，以纯挂载方式运行，不改内核、无构建步骤、零运行时依赖。装上后在模型选择器中出现免费车道（OpenCode 免密网关、Kilo 公共网关）、十个账号渠道、聚合 77 家提供商的 Key 渠道，以及可串联降级的路由链。另提供 OpenAI 兼容的本地网关（Chat Completions/Responses/Anthropic Messages 三种线协议）、tool_result 重写省 token、用量看板。免费额度由上游单方面提供，可能限流、收费或下线，且 prompt 可能被上游记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 18,11 位贡献者
- 涨星:近 1 天 **+2,787**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 23,786(24 个 release)
- 平台:— · 协议:OPENAI-API / OLLAMA

## 能力要点

- 免费车道直连 OpenCode/Kilo 网关，无需账号、Key 或配额
- 本地网关提供 Chat Completions、Responses、Anthropic Messages 三种线协议
- 77 家提供商聚合渠道与多模型降级路由链
- 请求前重写 tool_result 压缩工具输出

## 适用场景

- 不申请 API Key 直接在 dsh 里对话使用前沿模型
- 把自有账号渠道和 Key 渠道串成一条自动降级链
- 让本机其它工具通过本地网关复用同一份模型清单
- 查看本机 Token 用量、输出速度与首字延迟

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L54: dsh-our-free-model 是 DeepSeek Harness（dsh）的一个模型 provider 插件。装上之后，输入框的模型选择器里会多出几组模型，其中免费车道不需要账号、Key 或后台配额。
> L68: |让本机其它工具复用|本地网关提供 Chat Completions、Responses 与 Anthropic Messages 三种线协议|
> L66: |用自己买的 Key|聚合渠道内置 77 家提供商，写入 Key 后以 `provider/model` 进入同一份清单|

## 星数曲线

```mermaid
xychart-beta
    title "Ebony-Vinyl/dsh-our-free-model 星数(近 26 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 35775 --> 98770
    line [52672, 54167, 55662, 41024, 66106, 68659, 69949, 71275, 72731, 74236, 75665, 77268, 78495, 79756, 80953, 82059, 83055, 83918, 85063, 87074, 88142, 89087, 90613, 91569, 92655, 93521]
```

2026-10-31 52,672 → 2026-12-04 93,521（+40,849）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `e6686138d69e` · [字段定义](../../DATASET.md)*
