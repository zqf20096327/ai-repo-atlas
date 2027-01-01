# estwald11/extended-context

⭐ 3 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/estwald11/extended-context) · 个人维护

**把项目文件夹转为缓存子代理池的 MCP server，作为 RAG 的替代**

一个 MCP server，将整个项目文件夹切成约 80k token 的片段，分配给并行、缓存的无状态子代理，子代理返回带出处的逐字事实或 NO，总上下文覆盖 100% 文件夹，不使用嵌入或摘要。编排器与子代理角色分离，支持任意 MCP 客户端与后端。需 Python 3.12+，OCR 扫描件可选 Tesseract，.p7m 可选 OpenSSL。README 称在 50–100 GB 文档上用特定模型组合验证过。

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

- 子代理无状态设计：缓存前缀+单问题，调用后丢弃问答内容
- 支持 60 分钟 TTL 缓存保温（agents.py hold，约 1/20 负载成本）
- 后端可配置：云端 API 或本地 CLI 子进程、openai-compatible（Ollama、vLLM 等）
- 提供 100% 覆盖验证命令（agents.py verify）

## 适用场景

- 对超大且杂乱的文档档案做问答而不建 RAG 索引
- 需要带文档出处引用（[#doc p.page]）的检索式回答
- 在任意 MCP 客户端中接入整个项目文件夹作为工具

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L9: `extended-context` is an MCP server that turns an entire project folder into a **tool** for your standard AI agent. 
> L11: Works on folders of any size. Validated on **50–100 GB of chaotic documents** (PDFs, `.p7m`, drawings, scans, Excel

## 星数曲线

```mermaid
xychart-beta
    title "estwald11/extended-context 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a2d0148a1802` · [字段定义](../../DATASET.md)*
