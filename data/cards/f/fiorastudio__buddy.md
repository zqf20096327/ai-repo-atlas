# fiorastudio/buddy

⭐ 121 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/fiorastudio/buddy) · 组织维护

**为 AI 编码 CLI 提供跨客户端虚拟宠物伙伴与代码审查反馈的 MCP 服务器**

一个本地优先的 MCP 服务器，在终端中提供持久化虚拟宠物伙伴：21 个物种、5 项属性、心情与 XP 升级系统，状态存于本地 SQLite，跨会话与跨客户端保留。核心功能 Guard Mode 从对话构建本地有向图，由宿主 LLM 抽取带认知依据类型的声明，检测 3 类 caution 与 3 类 kudos 模式并给出提示。面向使用 Claude Code、Codex、Gemini、Copilot、Cursor 等 CLI 的开发者。提供一键安装脚本自动配置支持的客户端；本地运行，无网络代码。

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

- MCP 服务器形态，跨 Claude Code/Codex/Gemini/Copilot/Cursor 等客户端持久使用
- Guard Mode 基于本地声明图谱检测 6 种推理模式（caution/kudos）
- 21 个物种、5 项属性、XP 升级与持久记忆系统
- 数据全部本地存储于 SQLite，无网络代码，30 天自动清理

## 适用场景

- 在 AI 编码助手会话中拦截未经验证的假设性推理
- 让终端里的编码伙伴跨客户端、跨会话保留成长状态
- 为编码会话加入个性化的代码审查反馈语气

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L30: Buddy is a local-first MCP companion that persists across sessions and clients, reacts to your work, and can catch 
> L63: - **Works across clients and chat surfaces.** Buddy is an MCP server, not a one-client hack, and it can ride throug
> L216: 2. Installs dependencies and builds the MCP server

## 星数曲线

```mermaid
xychart-beta
    title "fiorastudio/buddy 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-19", "2026-12-27"]
    y-axis "stars" 119 --> 122
    line [120, 121, 120, 120]
```

2026-11-28 120 → 2026-12-27 120（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `670f2d95e2b8` · [字段定义](../../DATASET.md)*
