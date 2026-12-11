# azzammohammadalazzam4-maker/NEXUS-AI

⭐ 6 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/azzammohammadalazzam4-maker/NEXUS-AI) · 个人维护

**本地优先的模型编排服务器：路由任务到已有模型并记录决策**

以 FastAPI 服务器形式运行的模型编排层：发现各 provider 已有的模型，按 6 种模式（balanced/fast/quality 等）基于质量、延迟、成本等权重路由任务，记录每次决策并提供 REST API（49 端点）与 Vite+React 仪表盘。通过 Ollama 使用本地模型，兼容任意 OpenAI 端点，内置 mock provider 供离线测试。状态存 SQLite，无数据库服务器。声明处于早期开发（0.1.0），仓库尚无自动化测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 6 种路由模式，按质量/延迟/成本等权重决策并全部记录
- 模型发现接口不靠猜测名称，直接列出 provider 实际拥有的模型
- 运行追踪含结果、日志与 SSE 事件流
- 内置 mock provider 支持离线演示与测试

## 适用场景

- 把本地与远程多个已有模型统一编排到单一 API 后面
- 按成本或延迟策略自动选择执行任务的模型
- 需要审计每次模型路由决策的场景

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **NEXUS AI** is an offline-first intelligence orchestration layer: one server
> L9: It is **not** a chatbot and it does not train or host models. It orchestrates
> L12: **Status:** early development (0.1.0). The server runs and serves its API; there

## 星数曲线

```mermaid
xychart-beta
    title "azzammohammadalazzam4-maker/NEXUS-AI 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-10 6 → 2026-12-11 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `640633042a5e` · [字段定义](../../DATASET.md)*
