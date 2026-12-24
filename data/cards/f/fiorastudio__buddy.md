# fiorastudio/buddy

⭐ 120 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/fiorastudio/buddy) · 组织维护

**给 AI 编程 CLI 加持的虚拟宠物伙伴，提供带人格的代码审查提醒**

一个本地优先的 MCP 服务器，为 Claude Code、Codex、Gemini、Copilot、Cursor 等 CLI 客户端提供持久化虚拟宠物伴侣：21 个物种、5 项属性、心情系统、XP 升级与本地 SQLite 记忆，可在任务完成后做出反应式评论。Guard Mode 从对话构建本地有向图，由宿主 LLM 抽取带认识论基础标签的声明，检测 6 种推理模式并给出温和提示。数据全部本地存储，无网络代码，30 天自动清理。安装脚本自动配置支持的客户端，需要 node 18+ 与 git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 21 个物种、5 项属性、XP 升级与心情系统的持久宠物
- Guard Mode 检测 6 种推理模式（假设链、回声室等）并输出提示
- 跨客户端 MCP 支持，一次安装配置多个 CLI
- 声明数据本地 SQLite 存储，无网络代码，30 天自动清理

## 适用场景

- 在终端编程时获得带人格的代码审查反馈
- 拦截 AI 会话中未经检验的假设和推理论证
- 在多个 CLI 客户端间保留同一只宠物伴侣状态

## 场景标签

`代码审查` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L30: Buddy is a local-first MCP companion that persists across sessions and clients, reacts to your work, and can catch 
> L63: - **Works across clients and chat surfaces.** Buddy is an MCP server, not a one-client hack, and it can ride throug
> L166: Guard mode builds a local directed graph from your conversation. The host LLM extracts claims — assertions tagged 

## 星数曲线

```mermaid
xychart-beta
    title "fiorastudio/buddy 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-19", "2026-12-24"]
    y-axis "stars" 119 --> 122
    line [120, 121, 120, 120]
```

2026-11-25 120 → 2026-12-24 120（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `26d17c85ce93` · [字段定义](../../DATASET.md)*
