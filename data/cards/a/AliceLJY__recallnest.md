# AliceLJY/recallnest

⭐ 18 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/AliceLJY/recallnest) · [官网](https://aliceljy.github.io/recallnest/) · 个人维护 · 中文 README

**MCP 客户端共享本地记忆层：跨终端存取可复用上下文**

本地优先的记忆系统，以 LanceDB 为存储，将分散在各编码代理窗口中的对话上下文转为可复用知识，供所有支持 MCP 的客户端共享读写。提供 MCP（stdio）与 HTTP API 双接口，内置 6 通道混合检索（默认仅向量）、会话检查点恢复、三层压缩蒸馏、记忆演化与 4 级隐私分层。默认配置下对话转录不再入库，原始会话需另行索引或交给专用会话搜索工具；HTTP API 仅绑定本地，跨机访问需通过只读网关与隧道。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LanceDB 共享索引，MCP（stdio）+ HTTP API 双接口
- 6 通道混合检索：向量 + BM25 + 多向量 + 知识图谱 PPR（BM25/图默认关闭）
- 记忆演化：衰减评分、晋升门控、冲突合并与 4 级隐私分层
- CC 插件一条命令接入 Claude Code，支持 ssh 共享远程存储

## 适用场景

- 让 Claude Code 与 Codex、Kimi 等多个编码代理共享同一份项目记忆
- 跨窗口/跨机器恢复上次会话的调试决策与项目配置
- 把多个来源的对话历史导入并整理为可检索的长期记忆
- 手机端 AI 应用通过只读网关读取本地记忆

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L7: A local-first memory system backed by LanceDB that turns scattered conversation history into reusable knowledge — sh
> L23: RecallNest is **one LanceDB-backed memory layer that all of them read and write**. Context stored in one window is 
> L65: |**Dual Interface**|MCP (stdio) for CLI tools + HTTP API for custom agents|

## 星数曲线

```mermaid
xychart-beta
    title "AliceLJY/recallnest 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-18", "2026-12-31", "2027-01-02"]
    y-axis "stars" 14 --> 19
    line [15, 16, 18, 18]
```

2026-12-03 15 → 2027-01-02 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4a3e7fd19b52` · [字段定义](../../DATASET.md)*
