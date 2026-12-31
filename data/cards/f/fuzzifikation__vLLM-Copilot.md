# fuzzifikation/vLLM-Copilot

⭐ 13 · TypeScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/fuzzifikation/vLLM-Copilot) · 个人维护

**VS Code 扩展：在 GitHub Copilot 中直接使用自建 vLLM 模型服务**

一个 VS Code/VSCodium 扩展，把用户自有服务器上的模型（以 vLLM 为主后端）接入 GitHub Copilot 聊天与 Agents 窗口的模型选择器。为 vLLM 提供专属请求参数、每请求服务端指标与 Deep-Dive 视图；OpenRouter 作为托管远端，llama.cpp/LM Studio/Ollama 获得核心功能集。可选的 DeepSeek Harness 在独立 agent 标签页运行同样模型，无需 Copilot 登录。Dashboard 汇总用量与成本；扩展自身无订阅、无中心服务、无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 Copilot 模型选择器中注册自有模型，保留端点、凭证、采样参数与命名模式
- vLLM 专属：请求参数、每请求服务端指标（KV cache、吞吐、TTFT、队列）与 Deep-Dive 视图
- 可选 DeepSeek Harness：独立 agent 循环，可在无 Copilot 的 VSCodium 中运行
- 声明无订阅、无中心服务、无自带遥测，并提供数据流出标志面板

## 适用场景

- 让 GitHub Copilot 使用自托管 vLLM 服务器上的模型
- 通过 OpenRouter 在 Copilot 中调用线上模型目录
- 在没有 Copilot 的编辑器中用 Harness 标签页运行 agent 会话
- 查看各模型 token 用量与成本统计

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: Run models from your own servers, or from OpenRouter, inside GitHub Copilot and the VS Code Agents window. The optio
> L11: vLLM is the primary backend and gets its request parameters, per-request server metrics, and Deep-Dive view. OpenRo
> L73: |vLLM|Primary. Full feature set, including vLLM-specific request parameters, per-request server metrics, and Deep-D

## 星数曲线

```mermaid
xychart-beta
    title "fuzzifikation/vLLM-Copilot 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-02 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6607b9b850dd` · [字段定义](../../DATASET.md)*
