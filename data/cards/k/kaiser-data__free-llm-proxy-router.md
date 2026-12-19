# kaiser-data/free-llm-proxy-router

⭐ 45 · Go · MIT · 推送 2026-12-18 · [GitHub](https://github.com/kaiser-data/free-llm-proxy-router) · 个人维护

**把多个免费 LLM 额度聚合成一个本地 OpenAI 兼容端点并自动回退**

单个静态 Go 二进制实现的本地代理：将 Groq、Gemini、Cerebras、OpenRouter、Mistral、NVIDIA 等官方免费额度的模型目录每周自动扫描聚合（458 个免费模型），暴露为一个 localhost OpenAI 兼容端点。请求可用 model=auto 或策略（coding/speed/long_context 等）发起，回退链按 429/404/401/超时等状态做冷却、换 key、降级可靠性评分，流式 SSE 透传。约 10 MB 二进制、空闲约 12 MB 内存，预编译覆盖 linux/arm v6-v7、riscv64、amd64 与 macOS/Windows。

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

- 扫描 15 个 provider 的模型 API，每周重建 458 个免费模型目录
- 按状态码分级冷却：429 到重置时间、404 一小时、坏 key 十分钟
- 流式 SSE 在首个内容块前仍可回退，失败时返回 503 而非伪造回答
- 静态单二进制，无运行时无数据库，可在 512 MB 内存的小板卡上运行

## 适用场景

- 给依赖免费额度的脚本或编码 agent 提供不中断的本地 API 端点
- 在树莓派/RISC-V 板卡上为本地 agent 聚合所有免费推理额度
- GUI 工具（Continue、Cline、Open WebUI）统一指向一个本地模型列表

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **One Go binary turns every free LLM tier you have into a single OpenAI-compatible endpoint.**
> L44: |**458 free models from 15 providers**|Found by scanning the providers' own model APIs, rescanned every week. No ha
> L82: ## Why not a full AI gateway?

## 星数曲线

```mermaid
xychart-beta
    title "kaiser-data/free-llm-proxy-router 星数(近 16 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 16 --> 47
    line [18, 19, 21, 23, 26, 27, 29, 31, 32, 34, 36, 39, 41, 42, 43, 45]
```

2026-11-20 18 → 2026-12-19 45（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `56c02e17e309` · [字段定义](../../DATASET.md)*
