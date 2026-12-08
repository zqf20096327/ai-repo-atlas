# kristopolous/dyva

⭐ 36 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/kristopolous/dyva) · 个人维护

**路由到公网 Ollama/vLLM 等推理主机的动态代理**

Dyva 是一个动态代理：从 Shodan、ZoomEye、Censys、Hunter.how、FOFA 等搜索引擎发现公开的推理主机，统一路由到 Ollama、vLLM、LM Studio、llama.cpp、ComfyUI 等多种后端，提供故障转移、上下文压缩与蜜罐检测。以模型查询语法（按名称/大小/日期切片、逗号回退、竖线池化）选取模型子集。兼容 Ollama、OpenAI、Anthropic API，可接入编码工具与桌面 agent。通过 uvx 或一键脚本安装，README 同时警示扫描公网主机可能触发 CDN 临时封禁。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一路由 20 种推理后端，含 failover 与蜜罐检测
- 模型查询语法：glob/回退/池化/按大小与日期过滤
- 兼容 ollama、OpenAI、Anthropic 三种 API
- 内存占用低于 300MB，支持 Linux/Windows/Mac/Android

## 适用场景

- 把分散的多台本地推理主机统一成一个 API 入口
- 在编码工具中通过 OpenAI 兼容接口调用公网推理池
- 用查询语法按大小/日期挑选可用模型并自动回退

## 场景标签

 · 领域:LLM 基础设施/推理路由

## 证据(README 行号)

> L10: **Dyva** is a dynamic proxy that routes to
> L15: Dyva is capable of text generation, embeddings, systemone (JEV) decision models, vision, tool calling, image genera
> L17: It's ollama, OpenAI, and Anthropic compatible so you can use it in coding harnesses, desktop agents like hermes, or

## 星数曲线

```mermaid
xychart-beta
    title "kristopolous/dyva 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-19", "2026-11-21", "2026-11-26", "2026-12-08"]
    y-axis "stars" 31 --> 37
    line [32, 33, 34, 36, 36]
```

2026-11-08 32 → 2026-12-08 36（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `bf9a507d9439` · [字段定义](../../DATASET.md)*
