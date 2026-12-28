# ollama/ollama-python

⭐ 10,846 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ollama/ollama-python) · [官网](https://ollama.com) · 组织维护

**Python 开发者接入 Ollama 运行本地/云端模型的官方库**

Ollama 官方 Python 库，将 Python 3.10+ 项目接入 Ollama 运行时。API 围绕 Ollama REST API 设计，覆盖 chat/generate/embed（含批量）/list/show/create/copy/delete/pull/push/ps 等接口；支持流式响应、同步 Client 与 AsyncClient 异步请求、自定义 host 与请求头。依赖已安装并运行的 Ollama；可通过本地 Ollama 或 ollama.com API（需 API key）调用云模型。另含 systemone 接口，本地需 v0.35+ 模型，云端为付费计划。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 围绕 Ollama REST API 设计的 chat/generate/embed/list/pull/push 等全套接口
- 流式响应与 AsyncClient 异步请求，支持自定义 host/headers（基于 httpx）
- 通过本地 Ollama 或 ollama.com Cloud API（API key）调用云模型
- systemone 决策问答接口：choice/noul/score 题型，本地 nimble/clef 或云端 clef:cloud

## 适用场景

- 在 Python 应用中调用本地 Ollama 模型做对话/生成/嵌入
- 通过 AsyncClient 与流式响应构建异步 LLM 服务
- 用 embed 接口批量生成文本向量
- 通过 ollama.com 云 API 在本地工作流中调用大模型

## 场景标签

 · 领域:LLM 基础设施/客户端库

## 证据(README 行号)

> L3: The Ollama Python library provides the easiest way to integrate Python 3.10+ projects with Ollama.
> L127: The Ollama Python library's API is designed around the Ollama REST API

## 星数曲线

```mermaid
xychart-beta
    title "ollama/ollama-python 星数(近 27 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 10736 --> 10856
    line [10746, 10748, 10749, 10754, 10758, 10764, 10768, 10770, 10776, 10787, 10794, 10799, 10800, 10804, 10809, 10813, 10826, 10830, 10832, 10833, 10834, 10835, 10839, 10843, 10842, 10845, 10846]
```

2026-11-29 10,746 → 2026-12-28 10,846（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `6890c45f173e` · [字段定义](../../DATASET.md)*
