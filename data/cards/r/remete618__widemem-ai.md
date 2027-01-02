# remete618/widemem-ai

⭐ 52 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/remete618/widemem-ai) · [官网](https://widemem.ai) · 个人维护

**给 LLM 应用和 agent 的本地记忆层：事实抽取、冲突消解与置信检索**

以 Python 库与 MCP 服务器形式提供的本地记忆层：从对话中抽取事实、按重要性与时间衰减排序、一次 LLM 调用批量消解矛盾（ADD/UPDATE/DELETE），检索结果附带 HIGH/MODERATE/LOW/NONE 置信度。默认全本地运行（Ollama、sentence-transformers、FAISS、SQLite），云提供方（OpenAI/Anthropic）为可选项；另提供 REST 服务器与 LangChain Retriever 集成。基准 LoCoMo 得分 55.15%，处于其对比页八系统下半区，且本地默认路径未跑基准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 事实抽取 + 一次 LLM 调用的批量矛盾消解（ADD/UPDATE/DELETE）
- 检索返回四档置信度，agent 可据此拒答
- 默认 Ollama + sentence-transformers + FAISS + SQLite 全本地栈，可离线运行
- MCP server 适配 Claude Desktop 与 Cursor，附 REST 服务器与 LangChain Retriever

## 适用场景

- 给 Claude Desktop/Cursor 等客户端加本地长期记忆
- 让 agent 记住用户偏好与健康等 YMYL 事实并检测矛盾
- 数据不出本机的自托管记忆存储

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12: widemem is a local-first memory layer for LLM apps. It extracts facts from conversations, ranks them by importance 
> L122: widemem is developer infrastructure, provided under Apache 2.0 as is. It is not medical, legal, tax or financial a

## 星数曲线

```mermaid
xychart-beta
    title "remete618/widemem-ai 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-30", "2027-01-02"]
    y-axis "stars" 49 --> 53
    line [50, 51, 52, 52]
```

2026-12-04 50 → 2027-01-02 52（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `33008effbe3f` · [字段定义](../../DATASET.md)*
