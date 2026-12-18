# glanzz/context-branching

⭐ 11 · Python · 推送 2025-12-26 · [GitHub](https://github.com/glanzz/context-branching) · 个人维护

**LLM 会话检查点分支 SDK：隔离探索避免上下文污染**

面向 LLM 应用开发者的 Python SDK，提供类 Git 的会话分支机制：在决策点创建不可变检查点，在隔离分支中并行探索不同方案，可自由切换分支、选择性把探索所得消息注入回主会话，并支持检查点导出/导入以共享可复现的会话状态。存储后端可插拔（文件/内存/自定义）。README 还附 30 个会话场景的上下文污染量化评测数据与 CLI/Web 两个示例应用。版本 0.1.0，自述为研究原型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 不可变检查点与分支创建/切换/注入的完整 API
- 存储后端可插拔：文件、内存或自定义实现
- 检查点导出/导入以共享会话状态
- 附 30 个场景的上下文污染量化评测结果

## 适用场景

- 与 LLM 探索多种重构方案时不污染主对话
- 调试时并行验证多个假设再汇总回主会话
- 团队间共享可复现的会话状态快照

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Solution:** Context Branching SDK provides Git-like branching for LLM conversations:
> L126: - `get_current_context() -> List[Message]` - Get full context for LLM

## 星数曲线

```mermaid
xychart-beta
    title "glanzz/context-branching 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-17", "2026-12-18"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-10 10 → 2026-12-18 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `bebea8804bec` · [字段定义](../../DATASET.md)*
