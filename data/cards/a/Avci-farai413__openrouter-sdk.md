# Avci-farai413/openrouter-sdk

⭐ 671 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Avci-farai413/openrouter-sdk) · [官网](https://avci-farai413.github.io/openrouter-sdk/) · 个人维护

**面向集成工程师的 OpenRouter 类型化流式聊天客户端 SDK**

独立开发的类型化客户端库，通过 OpenRouter 接口提供流式聊天补全、模型列表获取与多提供商路由回退。核心机制：类型化请求构建器在编译期校验请求字段、流式处理器支持查看部分输出并中途中止以控制开销、类型化错误对象区分请求侧与提供商侧故障、回退链可序列化为共享配置供团队复用。面向 Windows 10/11，MIT 许可，定位为非官方独立客户端库，行为与配额由各提供商决定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 类型化请求构建器与类型化错误对象
- 流式聊天补全与中途中止能力
- 多提供商路由与可序列化回退链
- 模型列表端点获取并固化模型 ID

## 适用场景

- 在不同提供商之间做回退路由与延迟成本对比
- 用类型化构建器避免模型 ID 与请求字段的手写错误
- 将请求预设导出为共享配置供团队复用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Openrouter Sdk - streaming chat completions, model listings, typed client library, multi-provider routing, Windows 
> L19: An integrations engineer at a small studio, using Openrouter Sdk for about a year and a half. Most of the work is g
> L55: Set one habit from day one: always build requests through the typed builder, never raw maps. The compiler catches h

## 星数曲线

```mermaid
xychart-beta
    title "Avci-farai413/openrouter-sdk 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 630
    line [49, 188, 264, 373, 435, 504, 568, 578, 578]
```

2026-12-24 49 → 2027-01-02 578（+529）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `2861ef6fe137` · [字段定义](../../DATASET.md)*
