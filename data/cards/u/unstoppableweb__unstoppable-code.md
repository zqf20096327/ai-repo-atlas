# unstoppableweb/unstoppable-code

⭐ 91 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/unstoppableweb/unstoppable-code) · [官网](https://unstoppable.ai) · 组织维护

**并行运行多个编码 agent 的 AI IDE**

一个桌面与移动客户端，让用户在单个应用中并行运行 Claude Code、Codex、Cursor 及本地模型，每个任务使用独立 worktree、终端与浏览器，按仓库分组。提供后台静默运行、需要审批时手机推送、用量达到限额时切换 provider 继续会话、多模型混排的流水线编排与定时触发、以及从 Claude Code 与 Codex 导入项目和会话。桌面端支持 Apple Silicon/Intel、Windows x64、Linux x64/arm64 安装包，也可从源码构建；账户与云服务为托管闭源服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 并行运行，每个任务独立 worktree、终端和浏览器
- 用量达限时同一会话切换到其他 provider 或自有 AI 网关
- 多模型混排流水线（如 Claude 构建、GPT 审查、末尾跑测试），可共享给团队
- 移动端推送审批，脱离桌面也能回复 agent

## 适用场景

- 同时开多个编码任务，手机上审批 agent 的提问
- 按订阅计划混合使用 Claude Code、Codex、Cursor
- 订阅达到用量上限时切到 OpenRouter 网关继续任务
- 设置定时触发的多 agent 流水线

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Run Claude Code, Codex, Cursor, and local models in parallel, each in its own
> L52: - **Every agent, on your subscription:** run Claude Code, Codex, and Cursor on
> L145: - `clients/desktop/`: the desktop app for macOS, Windows, and Linux

## 星数曲线

```mermaid
xychart-beta
    title "unstoppableweb/unstoppable-code 星数(近 20 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05"]
    y-axis "stars" 23 --> 97
    line [29, 30, 31, 32, 34, 35, 36, 57, 66, 67, 71, 72, 75, 80, 83, 84, 87, 88, 89, 91]
```

2026-11-08 29 → 2026-12-05 91（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `5ef1be9d3d6f` · [字段定义](../../DATASET.md)*
