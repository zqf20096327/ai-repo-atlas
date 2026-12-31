# DevLoops-ai/unified-brain

⭐ 43 · Python · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/DevLoops-ai/unified-brain) · [官网](https://www.devloops.ai) · 组织维护

**给开发者的免 ReAct 循环 coding harness：一步证据、固定守卫**

unified-brain 是 DevLoops 发布的 coding harness，以一次性证据收集替代 ReAct 多轮循环：tree-sitter 解析与静态嵌入存入 SQLite/Semble 索引，决策模型（Jev）两阶段语义过滤后，将证据与问题合并为单次扁平调用交给 writer，最多三轮 writer 调用并夹带测试/编译检查。附带 rogue-protector 守卫（拦截模型请求的 shell 命令、检测规范博弈）与桌面应用（rogue-mini harness 界面）。每个回答从 git diff 派生，不改动用户的 git 索引。需 Python 3.11+、Node.js、OpenRouter key；仅 macOS 上开发测试，测试发现为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单步扁平证据调用替代 ReAct 累积式多轮循环
- tree-sitter + SQLite/Semble 持久索引，回答均从 git diff 派生
- rogue-protector 守卫逐条检查模型请求的 shell 命令
- 桌面应用提供 Cursor/Claude Code/Codex/Gemini CLI/Copilot CLI 钩子

## 适用场景

- 在大型仓库中快速获得代码级问题的回答
- 以更低 token 成本让 agent 生成代码变更
- 拦截与审查 agent 发出的危险 shell 命令

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L27: unified-brain is essentially an alternative to the ReAct loop.
> L69: |Evidence engine|the `.py` files at the top|Reads a repository with tree-sitter, keeps one SQLite index and one Sem
> L72: |The harness (rogue-mini)|`rogue-mini/`|mini-swe-agent's interface in front of our frame. What you type goes one of

## 星数曲线

```mermaid
xychart-beta
    title "DevLoops-ai/unified-brain 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-18", "2026-12-30", "2026-12-31"]
    y-axis "stars" 37 --> 44
    line [38, 39, 42, 43, 43]
```

2026-12-02 38 → 2026-12-31 43（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ace68a08640e` · [字段定义](../../DATASET.md)*
