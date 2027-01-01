# SinapsisHub/sinapsis-hub

⭐ 85 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/SinapsisHub/sinapsis-hub) · [官网](https://sinapsis.tech/) · 组织维护

**AI 生态统一契约框架：以可复用组件组合 AI 系统**

Sinapsis 提供一个统一的计算契约，将模型、框架、API、数据与自定义 Python 代码封装为可复用 Template，并组合为 Agent，允许不同依赖栈与执行环境共存于同一系统。核心机制是计算与执行分离：本地开发后可选择并发、多进程、远程或分布式执行策略。生态含 100+ 独立包，通过 CLI 安装所需的包（如 sinapsis-openai、sinapsis-doctr），需 Python 3.13+，另提供尚在开发中的 UI 与托管云服务 Sinapsis Cloud。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Template/Agent 组件模型：统一接口与共享数据模型组合异构技术
- 计算与执行分离，支持并发、多进程、远程与分布式负载
- 100+ 独立包生态，按需安装，各自维护依赖与发布周期
- 提供 Agent Skills 与可选 MCP server，供 AI 编码助手构建与调试

## 适用场景

- 将不同依赖栈的模型与 API 组合成一条 AI 工作流
- 构建 OCR、目标检测、语音转写等视觉/语音处理管线
- 本地开发后切换到远程或分布式执行而无需改代码

## 场景标签

`Agent 框架` `OCR` `目标检测` `语音识别` · 领域:Agent 开发

## 证据(README 行号)

> L14: Compose and build AI systems from reusable components. Combine models, frameworks, APIs, data, and custom code thro
> L191: Package capabilities as reusable **Templates**. Combine them into **Agents**, reuse them across applications, and 
> L209: A Template can run a model, call an API, train a network, process an image, query a database, wrap an existing lib

## 星数曲线

```mermaid
xychart-beta
    title "SinapsisHub/sinapsis-hub 星数(近 14 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-26", "2026-12-28", "2027-01-01"]
    y-axis "stars" 54 --> 87
    line [56, 57, 58, 62, 66, 69, 79, 80, 81, 82, 83, 84, 85, 85]
```

2026-12-03 56 → 2027-01-01 85（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `76b9fac2482c` · [字段定义](../../DATASET.md)*
