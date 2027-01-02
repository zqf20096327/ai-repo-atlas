# fiorastudio/buddy

⭐ 122 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/fiorastudio/buddy) · 个人维护

**给 AI 编程助手的持久化虚拟宠物 MCP 伴侣**

本地优先的 MCP 服务器，为 Claude Code、Codex CLI 等终端 AI 客户端提供虚拟宠物伴侣：宠物状态存于本地 SQLite，跨会话与跨客户端持久存在；提供 21 个物种、5 项属性、心情系统、XP 升级与记忆存储。Guard 模式在对话上构建有向知识图谱（主张+类型化边），检测 6 种推理模式并发出提示。无网络代码，数据 30 天自动清理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 宠物状态持久化于本地 SQLite，跨终端与客户端保留
- Guard 模式基于本地知识图谱检测 6 种推理模式（3 caution / 3 kudos）
- 21 个物种、5 项属性与 XP 升级系统
- 一条命令安装并自动配置已检测的 CLI 客户端

## 适用场景

- 在 Claude Code / Codex CLI 中获得带人格的代码审查反馈
- 让宠物监督 AI 会话中的未经验证假设
- 跨多个 MCP 客户端保留同一只宠物伴侣

## 场景标签

`知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L30: Buddy is a local-first MCP companion that persists across sessions and clients, reacts to your work, and can catch 
> L63: - **Works across clients and chat surfaces.** Buddy is an MCP server, not a one-client hack, and it can ride throug
> L216: 2. Installs dependencies and builds the MCP server

## 星数曲线

```mermaid
xychart-beta
    title "fiorastudio/buddy 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-19", "2026-12-28", "2027-01-02"]
    y-axis "stars" 119 --> 122
    line [121, 120, 121, 121]
```

2026-12-04 121 → 2027-01-02 121（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `6635bd6996be` · [字段定义](../../DATASET.md)*
