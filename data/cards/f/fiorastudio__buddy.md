# fiorastudio/buddy

⭐ 120 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/fiorastudio/buddy) · 组织维护

**为 AI 编程 CLI 提供持久化虚拟宠物伙伴与代码审查反馈**

以本地 MCP 服务器形式实现的虚拟宠物伴侣：提供 21 个物种、5 项属性、情绪与 XP 等级系统，宠物状态存于本地 SQLite，跨会话与客户端持久化。作为对 Anthropic 移除内置 /buddy 的社区复刻，可自动救援旧宠物或孵化新宠物。核心功能包含 Guard Mode——通过本地有向知识图谱追踪对话中的论断及其认识论基础，检测 6 种推理模式并给出提示；数据全程本地存储，无网络代码。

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

- MCP 服务器形式，支持 Claude Code/Codex/Gemini/Copilot/Cursor 等 CLI 客户端
- Guard Mode 构建本地知识图谱，标注 8 种认识论基础并检测 6 种推理模式
- 宠物状态持久化于本地 SQLite，21 个物种、XP 等级与情绪系统
- 安装脚本自动检测并配置已安装客户端

## 适用场景

- 在终端编程时让 AI 助手附带个性化代码反馈
- 检测 AI 与人共同构建在未验证假设上的推理循环
- 跨多个 AI CLI 客户端保留同一只宠物伴侣

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L30: Buddy is a local-first MCP companion that persists across sessions and clients, reacts to your work, and can catch 
> L63: - **Works across clients and chat surfaces.** Buddy is an MCP server, not a one-client hack, and it can ride throug
> L216: 2. Installs dependencies and builds the MCP server

## 星数曲线

```mermaid
xychart-beta
    title "fiorastudio/buddy 星数(近 6 点)"
    x-axis ["2026-10-28", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-22", "2026-11-30"]
    y-axis "stars" 115 --> 121
    line [116, 117, 116, 119, 120, 120]
```

2026-10-28 116 → 2026-11-30 120（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `416b2cb46068` · [字段定义](../../DATASET.md)*
