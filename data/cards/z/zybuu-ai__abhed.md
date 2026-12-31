# zybuu-ai/abhed

⭐ 12 · Go · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/zybuu-ai/abhed) · [官网](https://zybuu.com/abhed/) · 组织维护

**本地化部署的 agent 运行框架：数据不出内网的深度代理平台**

单文件 Go 二进制的 on-prem、可气隙部署 agent 平台，提供 CLI、Web 控制台与 REST/SSE API。内置工具调用（读/写/编辑/bash 等）、有序策略引擎、Seatbelt/bubblewrap/OCI/gVisor 执行沙箱、子代理、MCP 网关、BM25+向量混合检索、事件溯源会话与审计回放。模型不可知：通过 OpenAI 兼容适配器指向任意端点（vLLM、llama.cpp、Ollama、托管 API 等），API key 经环境变量解析不落盘。气隙离线签名包属企业版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单静态 Go 二进制，默认零外联，仅访问配置的模型端点
- 执行沙箱支持 Seatbelt/bubblewrap/OCI/gVisor 并经 24 项对抗测试
- 有序策略引擎：deny 绝对生效、破坏性操作逐次确认
- MCP 网关含工具投毒防御，所有不可信内容入站打标

## 适用场景

- 在内网/隔离环境中运行代码类 agent 任务
- 企业对 agent 工具调用做策略管控与全量审计
- 用自托管开源模型端点驱动编程代理

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L16: An on-prem, air-gap-capable deep agent platform. Model-agnostic by construction:
> L67: Point it at anything OpenAI-compatible — vLLM, SGLang, TensorRT-LLM, llama.cpp,
> L151: Control   Orchestrator → Context → Policy → Tool router    ← the harness

## 星数曲线

```mermaid
xychart-beta
    title "zybuu-ai/abhed 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-25", "2026-12-31"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-02 11 → 2026-12-31 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `2a701e0cc0a2` · [字段定义](../../DATASET.md)*
