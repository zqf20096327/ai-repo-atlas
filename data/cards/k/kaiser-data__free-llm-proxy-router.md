# kaiser-data/free-llm-proxy-router

⭐ 49 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/kaiser-data/free-llm-proxy-router) · 个人维护

**将多个免费 LLM 额度聚合为单一 OpenAI 兼容本地端点的 Go 代理**

单个静态 Go 二进制，把用户持有的各家免费 LLM 额度统一暴露为 localhost 上的 OpenAI 兼容端点。启动时扫描各 provider 模型 API 自动发现免费模型（每周重建目录），请求按策略排序后沿回退链调用；针对 429/404/401/5xx 等错误分别执行冷却、换 key、换模型，客户端只见正常 200。仅支持官方免费 API key，不做 OAuth 或会话复用；全部上游失败时返回 503 而非伪造回答。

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

- 自动扫描 14 家 provider 的模型 API，内置约 390 个免费模型目录，每周重建
- 按错误类型回退：429 等待重置时间、404 模型冷却一小时、坏 key 自动换下一个 key
- 单个约 9 MB 静态二进制，无运行时无数据库，空闲内存约 11 MiB
- 支持 model=auto、策略名（coding/speed/long_context）或指定模型，SSE 流式透传

## 适用场景

- 让依赖单一免费额度的脚本或 agent 在限流后自动切换到其他免费模型
- 在树莓派等低配板子上为本地 agent 提供统一的模型 API 端点
- 给 Continue/Cline 等 GUI 工具配置一个聚合多个免费额度的 OpenAI 兼容 provider

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **One Go binary turns every free LLM tier you have into a single OpenAI-compatible endpoint.**
> L43: |**Fallback that reads the error**|A `429` waits out the provider's own reset time, a `404` retires the model for a
> L58: This proxy does that once, locally, for every tool you use.

## 星数曲线

```mermaid
xychart-beta
    title "kaiser-data/free-llm-proxy-router 星数(近 17 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 21 --> 51
    line [23, 26, 27, 29, 31, 32, 34, 36, 39, 41, 42, 43, 45, 46, 48, 49, 49]
```

2026-11-27 23 → 2026-12-26 49（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `82cbbbb41f3f` · [字段定义](../../DATASET.md)*
