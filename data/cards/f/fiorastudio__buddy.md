# fiorastudio/buddy

⭐ 121 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/fiorastudio/buddy) · 组织维护

**为 AI 编码助手提供持久化虚拟宠物与代码评审反馈的 MCP 服务器**

一个本地优先的 MCP 服务器，为 Claude Code、Codex、Gemini、Copilot、Cursor 等 CLI 客户端提供跨会话持久的虚拟宠物伴侣：21 个物种、5 项属性、心情系统、XP 升级与本地 SQLite 持久化记忆。Guard Mode 通过本地有向图追踪对话推理结构，识别 6 种推理模式并给出提示；数据完全本地存储，无网络代码，30 天自动清理。安装脚本克隆仓库、构建 MCP 服务器并自动配置检测到的客户端。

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

- 以 MCP 服务器形式跨客户端运行，状态持久于本地 SQLite
- Guard Mode 构建本地推理有向图，输出 6 种 caution/kudos 提示（每次约 500-1000 token）
- 21 个物种、XP 升级、心情系统与持久记忆
- 安装脚本自动配置 Claude Code/Codex/Copilot/Cursor 的 MCP 与 hook

## 适用场景

- 为不同 CLI 编码助手保留跨会话的宠物伴侣状态
- 在编码会话中收到对未验证假设的提醒
- 通过 OpenClaw 在 WhatsApp/Telegram 中使用同一伴侣

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L30: Buddy is a local-first MCP companion that persists across sessions and clients, reacts to your work, and can catch 
> L63: - **Works across clients and chat surfaces.** Buddy is an MCP server, not a one-client hack, and it can ride throug
> L75: |**Cross-client setup**|Claude Code, Codex, Gemini, Copilot, Cursor, and other MCP-capable CLIs|

## 星数曲线

```mermaid
xychart-beta
    title "fiorastudio/buddy 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-19", "2026-12-28", "2026-12-30"]
    y-axis "stars" 119 --> 122
    line [120, 121, 120, 121, 121]
```

2026-12-01 120 → 2026-12-30 121（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 low · 依据 README sha `81fccf53ed7a` · [字段定义](../../DATASET.md)*
