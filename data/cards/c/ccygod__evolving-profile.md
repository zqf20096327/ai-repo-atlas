# ccygod/evolving-profile

⭐ 25 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ccygod/evolving-profile) · [官网](https://ccygod.github.io/evolving-profile/) · 个人维护 · 中文 README

**本地优先的 AI Agent 记忆系统，跨多个 AI 宿主共享**

以本地 Bank 形式为 AI Agent 提供持久记忆的 MCP 服务器/工具集，包含 Master Router、5 维条件偏好、三层场景摘要、实体图、分层 Recall/Research 检索、Agent 过程记忆与可视化 Trace 图共 7 个组件。声明所有数据本地存储、不上传云端，MIT 许可，附带 PersonaMem-32K 与 LongMemEval-S 上的自报基准，并在 7.0 版加入自带评测与统计准入机制；README 同时声明全部数字来自作者单机环境、无第三方复现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个记忆组件：分层路由、5D 条件偏好、三层场景摘要、实体图、分层检索、过程记忆、Trace 图
- 通过 MCP 桥接供 Claude Code、Codex、豆包等 6+ 宿主同时读写同一本地记忆库
- 声明 100% 本地运行、零字节上云，MIT 许可
- 自带可复现基准与统计准入规则（至少 6 固定 0 破坏等）

## 适用场景

- 让多个 AI 编码助手共享同一份长期记忆库
- 为 Agent 记录失败原因与修复路径，跨会话避免重复踩坑
- 在本地管理大规模记忆条目的去重与生命周期

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: *Put your agents into a real high-pressure workflow and flat summaries / vector RAG / endless `MEMORY.md` files hit
> L38: **Evolving Profile (EP 7.0)** breaks all four walls with **7 engineered combos** running 100% locally on your machi
> L97: One local Bank can be fed and queried simultaneously by **Codex**, **Claude Code CLI**, **Claude Desktop (Cowork/lo

## 星数曲线

```mermaid
xychart-beta
    title "ccygod/evolving-profile 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-07", "2026-12-16", "2026-12-28"]
    y-axis "stars" 22 --> 58
    line [49, 54, 55, 25, 25]
```

2026-11-30 49 → 2026-12-28 25（-24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `b208870737da` · [字段定义](../../DATASET.md)*
