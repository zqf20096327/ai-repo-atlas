# kaiser-data/free-llm-proxy-router

⭐ 48 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/kaiser-data/free-llm-proxy-router) · 个人维护

**把多家免费 LLM 额度聚合成一个 OpenAI 兼容本地端点的 Go 代理**

以单个静态 Go 二进制形式运行的本地代理：每周扫描各家提供商的模型 API 生成免费模型目录（426 个模型、15 个提供商），将请求指向本地 `localhost:8080/v1` 的 OpenAI 兼容端点；按策略（coding、speed、long_context 等）排序模型并构成 fallback 链，依据 429/404/401/5xx 等错误语义设置冷却与重试，失败时换下一个模型，直到全部失败返回 503。支持 SSE 流式透传、密钥轮换与跨重启的状态保存。预编译覆盖 amd64/arm64/armv6/armv7/riscv64、macOS、Windows 及 .deb/.rpm/.apk，也提供 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 426 个免费模型目录由扫描提供商模型 API 自动生成，每周更新
- 按错误类型区分处理：429 等待重置、404 冷却一小时、坏密钥轮换下一把
- 约 9 MB 静态二进制、空闲约 11 MiB 内存，可运行于 Pi Zero 与 RISC-V 板
- 任何 OpenAI API 兼容客户端可直接指向 localhost:8080/v1 使用

## 适用场景

- 让编码 agent 不因单一免费额度限流而中断任务
- 为 GUI 工具（Continue、Cline、Open WebUI 等）提供统一的本地模型端点
- 在树莓派等低配开发板上为本地 agent 汇聚全部免费模型额度

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **One Go binary turns every free LLM tier you have into a single OpenAI-compatible endpoint.**
> L43: |**Fallback that reads the error**|A `429` waits out the provider's own reset time, a `404` retires the model for a
> L70: 1. **Your tool** sends a normal OpenAI chat request, with `model` set to `auto`, a strategy (`coding`, `speed`, `lo

## 星数曲线

```mermaid
xychart-beta
    title "kaiser-data/free-llm-proxy-router 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 19 --> 50
    line [21, 23, 26, 27, 29, 31, 32, 34, 36, 39, 41, 42, 43, 45, 46, 48]
```

2026-11-24 21 → 2026-12-23 48（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b407fec05185` · [字段定义](../../DATASET.md)*
