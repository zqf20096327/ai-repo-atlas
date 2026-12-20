# GoSlowPoke168/openrouter-free-model-proxy

⭐ 10 · Python · 推送 2026-10-11 · [GitHub](https://github.com/GoSlowPoke168/openrouter-free-model-proxy) · 个人维护

**为开发者代理 OpenRouter 免费模型的本地路由服务，自动选择与故障切换**

本地运行的 OpenAI 兼容代理：应用将 base_url 指向它并发送 model:"auto"，由代理在 OpenRouter 免费模型目录中按排名分配可用模型，失败时自动切换到下一候选。启动与每日定时重建排名，按三级数据策略（private/logs/trains）分级，默认不选用会用提示词训练的端点，支持 strict/balanced/relaxed/loose 四种模式、流式回退、模型字符串别名与配置锁定。依赖 python3 与 git，仅依赖 requests，通过 systemd --user 服务或 Windows 计划任务后台运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容接口，改 base_url 即可接入现有应用，无需改代码
- 免费模型按排名自动选择，失败时无缝回退，流式在首个 token 前可回退
- 三级隐私分层与四种模式控制可选用端点，默认排除训练型端点
- 提供 /models、/status 等免密钥端点查看排名与缓存状态

## 适用场景

- 让多个应用共用 OpenRouter 免费模型而无需关心限流与模型过期
- 对提示词隐私有要求时按模式过滤训练/日志型免费端点
- 为 Open WebUI、Aider 等工具接入免费模型并自动故障切换

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: `openrouter-free-model-proxy` acts as an automatic router and manager for free OpenRouter models so you never have t
> L10: It's a small local proxy that is compatible with any LLM SDK like the OpenAI Python SDK. Any app in any language ca
> L195: `POST /v1/chat/completions` only (no legacy completions/embeddings yet). Binds localhost by default; widen `host` 

## 星数曲线

```mermaid
xychart-beta
    title "GoSlowPoke168/openrouter-free-model-proxy 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-20"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-18 10 → 2026-12-20 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `17534a792a70` · [字段定义](../../DATASET.md)*
