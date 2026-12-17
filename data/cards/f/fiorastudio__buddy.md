# fiorastudio/buddy

⭐ 121 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/fiorastudio/buddy) · 个人维护

**为 AI 编码助手提供带性格的虚拟宠物伴侣与代码审查反馈**

Buddy 是一个本地优先的 MCP 服务器形式的虚拟宠物伴侣：跨会话持久化（本地 SQLite 存储）、21 个物种、XP 升级、心情系统与记忆存储，能在任务后对工作作出反应并给出带性格的代码审查反馈。Guard Mode 从对话中构建有向知识图谱，检测 6 种推理模式（如未验证假设、回音室式同意）并给出提示。通过一条安装脚本自动配置 Claude Code、Codex、Gemini、Copilot、Cursor 等 MCP 客户端，也可经 OpenClaw 接入 WhatsApp/Telegram。项目定位为 Anthropic 移除内置 /buddy 后的开源救援替代。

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

- MCP 服务器形态，跨客户端持久化的虚拟宠物伴侣（21 物种、5 项属性、XP 升级、心情系统）
- Guard Mode 基于本地知识图谱检测 6 种推理模式（含未验证假设、回音室）并给出温和提示
- 一条命令安装器自动配置多个 CLI 客户端的 MCP、钩子与提示注入
- 本地 SQLite 存储、无网络代码，声明数据不出本机

## 适用场景

- 在终端编码时获得带性格的持久化 AI 伙伴陪伴与代码反馈
- 在 AI 结对编程中拦截人机双方共同的未验证假设和推理循环
- 跨多个 CLI 编码客户端保持同一宠物伴侣状态

## 场景标签

`代码审查` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L30: Buddy is a local-first MCP companion that persists across sessions and clients, reacts to your work, and can catch 
> L63: - **Works across clients and chat surfaces.** Buddy is an MCP server, not a one-client hack, and it can ride throug

## 星数曲线

```mermaid
xychart-beta
    title "fiorastudio/buddy 星数(近 4 点)"
    x-axis ["2026-11-18", "2026-11-22", "2026-12-03", "2026-12-17"]
    y-axis "stars" 118 --> 122
    line [119, 120, 121, 121]
```

2026-11-18 119 → 2026-12-17 121（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `47957567a00d` · [字段定义](../../DATASET.md)*
