# kaiser-data/free-llm-proxy-router

⭐ 32 · Go · MIT · 推送 2026-12-06 · [GitHub](https://github.com/kaiser-data/free-llm-proxy-router) · 个人维护

**把各家免费 LLM 额度聚合为单一 OpenAI 兼容端点的本地代理**

用 Go 编写的单个静态二进制，运行在本地，将用户持有的多家厂商免费额度（Groq、Gemini、Cerebras、OpenRouter、GitHub Models 等 16 家）暴露为一个 OpenAI 兼容端点。核心机制：从厂商模型 API 自动发现免费模型（每周重扫，479 个）、按策略排序（auto/speed/coding/long_context 等）、失败回退链（429/404/401 等状态触发冷却与切换）、流式透传，全部失败时返回 503 与 Retry-After。约 12 MB 内存占用，提供安装脚本、.deb/.rpm/.apk 包、Windows zip 与 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单静态二进制（约 10 MB，无运行时、无数据库），空闲内存约 12 MB
- 自动扫描 16 家厂商模型 API 生成免费模型目录，每周刷新
- 429/404/401 等状态驱动的按模型/按密钥冷却与回退链
- model=auto 或策略名（coding/speed/long_context 等）路由

## 适用场景

- 让依赖单个免费额度的脚本或编码 agent 在限额后自动切换到其他免费模型
- 多个 GUI 工具统一指向 localhost:8080/v1 共享一套免费额度
- 在树莓派、RISC-V 开发板等低配设备上为本地 agent 提供模型端点

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **One Go binary turns every free LLM tier you have into a single OpenAI-compatible endpoint.**
> L64: 1. **Your tool** sends a normal OpenAI chat request, with `model` set to `auto`, a strategy (`coding`, `speed`, `lo
> L107: In GUI tools (Continue, Cline, Open WebUI, LibreChat…), add an "OpenAI-compatible" provider with base URL `http://

## 星数曲线

```mermaid
xychart-beta
    title "kaiser-data/free-llm-proxy-router 星数(近 12 点)"
    x-axis ["2026-11-08", "2026-11-16", "2026-11-18", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-08"]
    y-axis "stars" 13 --> 33
    line [14, 16, 18, 19, 21, 23, 26, 27, 29, 31, 32, 32]
```

2026-11-08 14 → 2026-12-08 32（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `b81df8c07758` · [字段定义](../../DATASET.md)*
