# ForceCarpenterHearth/freellmapi-hub

⭐ 184 · 推送 2026-12-04 · [GitHub](https://github.com/ForceCarpenterHearth/freellmapi-hub) · 个人维护

**一键运行的开源 LLM 网关 Windows 发行版，聚合免费供应商接口**

tashfeenahmed/freellmapi 的社区分支：把上游需自行部署的 LLM 网关打包为 Windows 桌面服务与应用，提供托盘图标、开机自启、请求日志、每 30 秒的供应商健康检查与自动重路由、按供应商的额度仪表盘和本地生成的 API key。对外暴露单一 OpenAI 兼容 /v1 端点，聚合 87 个免费供应商与 1,313 个免费模型端点，也可接入自定义 OpenAI 兼容端点。提供安装包与便携版两种形态，面向不想配置 Node.js/Docker/终端的 Windows 用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一 OpenAI 兼容 /v1 端点聚合 87 个免费供应商与 1,313 个模型端点
- 每 30 秒供应商健康检查与故障自动重路由
- 按供应商的 token 额度仪表盘与本地 API key 映射
- 提供安装包与 USB 便携版，无需 Node.js/Docker/终端

## 适用场景

- 在 Windows 上把免费 LLM 供应商聚合成本地 OpenAI 兼容端点
- 给 OpenWebUI、Cursor、LobeChat 等客户端统一提供免费模型接入
- 追踪各免费供应商的当日额度消耗

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **Community fork of tashfeenahmed/freellmapi** — 10.1 billion tokens per month, 87 free LLM providers, 1,313 free mo
> L9: The upstream project is a gateway you deploy yourself. FreeLLMAPI Hub turns it into a **product you can run in one c
> L25: Works with OpenWebUI, Cursor, Continue, LobeChat, OpenClaw, any LangChain/LlamaIndex app, or plain `curl`.

## 星数曲线

```mermaid
xychart-beta
    title "ForceCarpenterHearth/freellmapi-hub 星数(近 13 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 180 --> 229
    line [213, 212, 211, 215, 210, 213, 215, 217, 218, 221, 224, 225, 184]
```

2026-12-05 213 → 2026-12-23 184（-29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `97aa9e766666` · [字段定义](../../DATASET.md)*
