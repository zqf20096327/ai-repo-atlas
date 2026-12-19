# lthoangg/OpenAgentd

⭐ 222 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/lthoangg/OpenAgentd) · [官网](https://openagentd.dev) · 个人维护

**本地运行的编码 Agent 桌面应用：全程展示工具调用与 diff**

在用户自己电脑上运行的编码 Agent 桌面应用：给定文件夹和任务后进行计划、读取、编辑代码并运行测试，用户可查看每次工具调用、每次 diff 及每轮成本。模型接入采用自带模型方式：API key、ChatGPT 登录、GitHub Copilot 或 Grok Build 订阅，或本地服务器（Ollama、LM Studio），key 留在本机。提供 Plan 审批、子 Agent 分工、Usage 成本统计、/btw 侧边提问，并有手机 App 通过 QR 连接同一会话；另有 CLI 后端可用于 CI 与无桌面机器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 计划、编辑代码、运行测试，工具调用/diff/成本全程可见
- Plan 标签中审批计划并可对段落批注
- 子 Agent 分工：本文件夹、worktree 或其他仓库，报告回传对话
- Usage 标签按工作区/会话/模型/工具统计花费、token 与缓存命中

## 适用场景

- 让 Agent 修改代码并逐项审查其工具调用与 diff 后再提交
- 通过手机 App 跟进并批准 Agent 的工作进度
- 用 CLI 在 CI 中让 Agent 审查 git diff

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: **OpenAgentd is an open-source coding agent that runs on your own computer and shows its work.** Give it a folder a
> L23: Open OpenAgentd, connect a model (an API key, a ChatGPT sign-in, a GitHub Copilot or Grok Build sign-in with a devi
> L49:  Connect the providers you already use; each agent names the model it runs on. Keys stay on this computer.

## 星数曲线

```mermaid
xychart-beta
    title "lthoangg/OpenAgentd 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-12-04", "2026-12-09", "2026-12-14", "2026-12-18", "2026-12-19"]
    y-axis "stars" 215 --> 223
    line [216, 217, 218, 219, 220, 221, 222, 222]
```

2026-11-20 216 → 2026-12-19 222（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9d319642e7b7` · [字段定义](../../DATASET.md)*
