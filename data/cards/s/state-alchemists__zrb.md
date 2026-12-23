# state-alchemists/zrb

⭐ 19 · Python · 推送 2026-12-21 · [GitHub](https://github.com/state-alchemists/zrb) · [官网](https://pypi.org/project/zrb/) · 组织维护

**终端编码 Agent 与任务流水线框架，用 Python 编排**

Zrb 是一个可接入构建流水线的终端编码 Agent：`zrb llm chat` 提供交互式编码会话（读写文件、权限门控下执行命令、网络搜索、跨重启记忆），同时作为任务运行器支持以 Python 定义任务、用 `>>` 组成 DAG，使 LLM 任务成为确定性流水线中的一个节点。工具、钩子、权限策略、提示词注入与历史处理均以 Python 在 `zrb_init.py` 中编写；复用 `.claude/skills/`、`CLAUDE.md`、MCP 服务器。通过 pip/install.sh/Docker/Termux 安装，支持终端、Web UI 与 CI 三种运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- `zrb llm chat` 终端编码会话：文件读写、权限门控命令执行、网络搜索、会话记忆
- LLMTask 可作为 DAG 节点与 CmdTask 组合，任务以底层命令退出码退出供 CI 判断
- Agent 的工具/钩子/权限策略/历史处理器均为纯 Python 可编程，无 DSL
- 兼容 Claude Code 的 skills、hooks 与 MCP 服务器资产

## 适用场景

- 把测试、部署等关键步骤写成 DAG 保证顺序执行
- 为代码库自动生成 Mermaid 状态图并渲染为 PNG
- 通过 Web UI 在本地启动和监控自动化任务
- 在 GitHub Actions/GitLab CI 中接入任务流水线

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: # 🤖 Zrb: A Coding Agent With a Build System Inside
> L5: **Zrb is a terminal coding agent you can wire into a build pipeline.**
> L9: The other half is why Zrb exists. A skill can *tell* an agent to run the tests before deploying; a DAG makes it impo

## 星数曲线

```mermaid
xychart-beta
    title "state-alchemists/zrb 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-24 19 → 2026-12-23 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `e0138c846694` · [字段定义](../../DATASET.md)*
