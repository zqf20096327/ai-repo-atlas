# Fandry96/k3-mcp-toolbox-public

⭐ 12 · Python · EPL-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/Fandry96/k3-mcp-toolbox-public) · 个人维护

**为编码 agent 提供 MCP 服务器与本地 GPU 语义记忆的工具箱**

一组面向 Windows/Linux 编码 agent 的 MCP 服务器集合：包括基于本地 EmbeddingGemma 2 GGUF 模型（经 llama-server 提供 embeddings 接口）的语义记忆，采用热/冷 MRL 索引分离与稠密+BM25 RRF 混合检索；另有进程看门狗、git worktree 子代理隔离、带 pickle 白名单防护的 PDF/DOCX 文档摄取、本地 llama-server 守护进程生命周期管理（含 VRAM 保护）等服务器。通过 pip 安装 Python 依赖，附离线验证测试脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | EPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 GPU EmbeddingGemma 2 语义记忆：热/懒加载索引分离，混合稠密+BM25 RRF 检索
- git worktree 子代理隔离：创建、合并与冲突回滚，带二进制白名单
- 本地 llama-server/GGUF 模型生命周期管理，含 VRAM 限制保护
- 文档摄取使用 _RestrictedUnpickler 白名单阻止任意 pickle 执行

## 适用场景

- 为编码 agent 提供本地向量检索与语义记忆服务
- 让子代理在隔离的 git worktree 中工作并自动合并
- 在本地管理 GGUF 模型与 llama-server 守护进程
- 对 PDF/DOCX 文档做本地嵌入与检索

## 场景标签

`向量数据库` `推理引擎` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: Production-tested MCP servers, local GPU embedding daemons, and agentic primitives for coding agents on Windows and
> L14: 1. **Local GPU Semantic Memory (`k3-mrl-memory` + `ensure_embed_server.py`)**:
> L21: 5. **Local LLM Lifecycle (`k3-local-llm`)**: Manages local `llama-server` daemons and GGUF models with VRAM envelop

## 星数曲线

```mermaid
xychart-beta
    title "Fandry96/k3-mcp-toolbox-public 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-14"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-12 12 → 2026-12-14 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `aa771a250f3d` · [字段定义](../../DATASET.md)*
