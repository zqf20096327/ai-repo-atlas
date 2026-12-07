# yy36295238/caravel-agent

⭐ 39 · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/yy36295238/caravel-agent) · [官网](https://www.caravelai.top/) · 组织维护 · 中文 README

**本地优先的多 AI 编码 Agent 并行工作台，给开发者集中派任务与验收代码**

一款桌面端工作台应用（macOS/Windows/Linux 安装包），把多个 AI 编码 Agent CLI（Claude Code、Codex、OpenCode、Grok、TRAE 等）的调用集中到同一界面：按项目创建并行任务、跟进执行状态与授权请求、查看代码 Diff 并在验收后合并或推送分支。技术栈为 Tauri + Rust 任务核心，通过 ACP、Codex App Server 或 CLI/JSONL 驱动本机 Agent，任务与会话保存在本机。安装包以 Apache 2.0 授权，但应用源码私有。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多项目并行派发任务并选择不同 Agent CLI
- 集中处理执行状态、权限确认与代码 Diff 审查
- 经 ACP、Codex App Server 或 CLI/JSONL 三类通路驱动本机 Agent
- 任务与会话保存在本机，本地优先

## 适用场景

- 同时给多个项目派发编码任务并集中跟进进度
- 在一个界面里审查多个 Agent 产出的代码 Diff
- 替代逐个终端窗口管理 Agent CLI 的工作方式

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7: 本地优先的多 AI 编码 Agent 工作台，把项目、任务、会话和代码验收放在一起。
> L54: 下图逐步演示一次任务如何从界面进入 Rust 任务核心，经 ACP、Codex App Server 或 CLI/JSONL 驱动本机 Agent，再统一落库并推送回界面；也展示了日程、飞书和手机端等其他入口。
> L61: 2. 准备 Git 和至少一个已安装、完成登录或配置的受支持 Agent CLI。

## 星数曲线

```mermaid
xychart-beta
    title "yy36295238/caravel-agent 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-07"]
    y-axis "stars" 26 --> 40
    line [27, 34, 33, 34, 35, 37, 38, 39, 39]
```

2026-11-07 27 → 2026-12-07 39（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e6b3fc9bf3eb` · [字段定义](../../DATASET.md)*
