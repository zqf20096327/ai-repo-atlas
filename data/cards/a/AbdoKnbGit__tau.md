# AbdoKnbGit/tau

⭐ 434 · TypeScript · 推送 2026-11-29 · [GitHub](https://github.com/AbdoKnbGit/tau) · 个人维护

**面向开发者的自适应编码 Agent 命令行工具，内置 30 个提供商适配**

Tau 是一个终端中运行的编码 Agent harness，通过 npx 安装后以 `tau` 命令启动，`/login` 选择提供商即可工作。内置完整 agent loop（tools、skills、subagents、MCP、LSP、hooks）、影子 git 快照与恢复、持久 Python 内核、终端 Mermaid 图、浏览器自动化、可对话的存活子代理、GitHub 自动化与故障回退。要求 Node.js 24 LTS（20.19+/22.12+ 亦可）及 Git、Bash、gh，可选 Go 构建原生辅助程序。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30 个提供商原生适配器，直连各提供商 API，无代理层
- 影子 git 仓库中的工作树快照，支持保存、diff 与恢复
- 持久 Python 内核：多文件任务单轮执行，减少上下文膨胀
- 可交互的持久子代理，支持并行编辑排队与独立模型配置

## 适用场景

- 在终端中让 AI Agent 直接修改和审查代码库
- 用手机远程查看、提示并批准本地运行的 Agent 会话
- 子代理用低价模型做检索以降低整体调用开销
- Agent 改坏代码后从快照恢复到之前的状态

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: Tau is an adaptive coding harness that is simple to use. It costs less to run, gives you higher quality output, and
> L65: Everything a full agent loop needs is built in: tools, skills, subagents, MCP servers, LSP and hooks. It all works 

## 星数曲线

```mermaid
xychart-beta
    title "AbdoKnbGit/tau 星数(近 14 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-23", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 418 --> 435
    line [422, 423, 419, 425, 427, 428, 429, 430, 432, 431, 432, 433, 434, 434]
```

2026-10-29 422 → 2026-12-01 434（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ad9bd64e57ea` · [字段定义](../../DATASET.md)*
