# Hive-Academy/PtahCode

⭐ 37 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Hive-Academy/PtahCode) · [官网](https://ptah.live) · 组织维护

**给用编码 CLI 的开发者的 Electron 桌面端：多智能体编排与本地项目记忆**

一个 Electron 桌面应用（Windows/macOS/Linux，Angular 界面），把已安装的编码 CLI（claude、codex 等）纳入统一会话管理：每个工作区一条会话栏（最多 20 个会话瓦片、9 个并行运行），主聊天可跑在 Claude agent runtime 或 Codex app-server 协议上，后台工作交给 CLI 通道。编排机制包括任务分类与深度标注、3 秒超时的快速决策模型调用、本地 90 天通过/失败矩阵与硬规则（review 不得用与 implement 同家族的模型），通道通过 ptah_outcome_report 回报形成闭环。本地项目记忆用 BM25+向量 RRF 融合检索，tree-sitter 索引覆盖 12 种语言。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多厂商编排：主聊天 Claude runtime 或 Codex app-server，后台 CLI 通道（claude/codex/copilot/cursor 等）
- 本地证据路由：90 天结果矩阵 + 任务分类 + review 不得同模型家族的硬规则
- 本地项目记忆：BM25+向量 RRF 融合检索，语义召回在 sqlite-vec 缺失时回退 BM25
- 语音指挥台、Apps 组件目录、注意力铃、Git review dock 与 Telegram/Discord/Slack 网关

## 适用场景

- 在一个桌面端统一管理多个编码 CLI 会话与子代理并行工作
- 根据历史通过率自动决定哪个模型/通道执行哪类任务
- 在本地索引仓库后做自然语言符号检索与依赖图分析
- 通过 Telegram/Discord/Slack 远程接管或审批代理工作

## 场景标签

`多智能体` `编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L41: PtahCode indexes the repository, keeps decisions after the chat ends, and runs specialized agents against that map.
> L47: Main chat can sit on Claude’s agent runtime or on Codex’s app-server. Installed CLIs can run in the background. A l
> L67: - **CLI lanes.** Supervised processes include `claude`, `codex`, `copilot`, `cursor`, `antigravity`, `opencode`, `g

## 星数曲线

```mermaid
xychart-beta
    title "Hive-Academy/PtahCode 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-12-05", "2026-12-10", "2026-12-20"]
    y-axis "stars" 34 --> 38
    line [35, 36, 37, 37]
```

2026-11-21 35 → 2026-12-20 37（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `88efec9b2e21` · [字段定义](../../DATASET.md)*
