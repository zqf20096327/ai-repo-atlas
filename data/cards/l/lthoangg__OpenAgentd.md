# lthoangg/OpenAgentd

⭐ 222 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/lthoangg/OpenAgentd) · [官网](https://openagentd.dev) · 个人维护

**本地运行的桌面编码 agent，可视化每次工具调用与改动**

开源桌面应用，在本机运行编码 agent：给定文件夹和任务后由 agent 规划、读改代码并运行测试，过程展示每次工具调用、代码 diff 与每轮花费。支持计划审批流程、把子任务交给其他 agent 副本（含独立 worktree）、Usage 页按模型/工具拆解开销、/btw 侧问不进入 agent 上下文。模型自带：API key、ChatGPT 登录、GitHub Copilot/Grok Build 订阅或本地 Ollama/LM Studio。macOS（Apple Silicon）与 Debian/Ubuntu 提供安装脚本，Windows 有 PowerShell 安装，另有 CLI/后端模式与手机端查看控制。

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

- 可视化每次工具调用、diff 与每轮 token/费用明细
- 计划生成与逐段批注审批工作流
- 多 agent 协作：子任务派发给自身副本或 worktree
- 自带模型接入：API key、ChatGPT/Copilot/Grok 登录或本地 Ollama/LM Studio

## 适用场景

- 让 agent 在本地仓库改代码并全程监督过程
- 在手机上跟踪并批准 agent 的执行步骤
- 按模型/工具统计编码 agent 的花费与效率

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L15: **OpenAgentd is an open-source coding agent that runs on your own computer and shows its work.** Give it a folder a
> L23: Open OpenAgentd, connect a model (an API key, a ChatGPT sign-in, a GitHub Copilot or Grok Build sign-in with a devi

## 星数曲线

```mermaid
xychart-beta
    title "lthoangg/OpenAgentd 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-25", "2026-12-04", "2026-12-09", "2026-12-14", "2026-12-17"]
    y-axis "stars" 215 --> 222
    line [216, 217, 218, 219, 220, 221, 221]
```

2026-11-18 216 → 2026-12-17 221（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8d19338ae724` · [字段定义](../../DATASET.md)*
