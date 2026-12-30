# dakotacookson/Llama-RPC-Farm

⭐ 16 · Python · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/dakotacookson/Llama-RPC-Farm) · [官网](https://github.com/dakotacookson/Llama-RPC-Farm/blob/main/README.md) · 个人维护

**家用多机 GPU 池化跑 llama.cpp 的统一管理面板**

将家中多台机器的 GPU/RAM 通过 llama.cpp RPC 池化为一个集群，通过 llama-swap 按需启停多个模型进程，对外暴露统一的 OpenAI 与 Anthropic 兼容端点；支持 Linux/Windows/macOS 混合组网、流量可视化、模型下载与存储同步、按用户访问密钥与请求限额、OIDC 单点登录。附带 Harness 聊天应用、MCP/Skills/RAG 等扩展。定位为本地/局域网使用，明示不支持公网多租户服务，RPC 端口需保持在可信网络内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多机 RPC GPU/RAM 池化与 per-tensor 设备分配可视化
- llama-swap 按需启停多模型并释放显存
- 统一 OpenAI/Anthropic 兼容网关（:8090）与按用户密钥/限额/OIDC
- 内置 Hugging Face GGUF 浏览下载与模型同步

## 适用场景

- 把家里几台不同显卡的电脑合并成一个推理端点
- 单卡跑不下的大模型跨多台机器切分运行
- 给家庭成员或小团队分配各自的模型访问权限
- 在局域网内按需切换服务多个本地模型

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L25: - **Not the goal:** public multi-tenant serving, a new inference runtime,
> L43: - **Serve many models on demand** — llama-swap starts and stops each model's
> L236: Point any OpenAI- or Anthropic-compatible client at the **gateway (`:8090`)**.

## 星数曲线

```mermaid
xychart-beta
    title "dakotacookson/Llama-RPC-Farm 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-16", "2026-12-30"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-01 15 → 2026-12-30 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `73c003e51db0` · [字段定义](../../DATASET.md)*
