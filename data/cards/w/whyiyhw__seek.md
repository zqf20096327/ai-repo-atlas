# whyiyhw/seek

⭐ 25 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/whyiyhw/seek) · [官网](https://seek.whyiyhw.com) · 个人维护 · 中文 README

**给开发者的本地编码 agent 引擎：单二进制、脚本可驱动**

用 Go 编写的无头编码 agent 引擎，以单个静态二进制（约 6 MB）分发，无守护进程、无 Python/Node 运行时。提供两种驱动方式：脚本/CI 通过 `seek --json -p` 读取逐行 JSON 事件流，编辑器/调度器通过 `seek acp` 走 Agent Client Protocol。内置计划模式（只读直至批准）、子 agent、定时任务（launchd/systemd/Task Scheduler）、记忆、MCP、检查点与撤销等。权限按启动方式分级，沙箱默认关闭。Anthropic 模型暂不能调用工具，无 SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单静态 Go 二进制，JSONL 事件流或 ACP 协议驱动，无守护进程
- 计划模式、子 agent、goal/autopilot 长任务、cron 定时与 judge 评分
- 按缓存命中优化提示历史，自测 95–97% 缓存命中率
- 分级权限表与可选沙箱（macOS Seatbelt / Linux Landlock）

## 适用场景

- 在 CI 或脚本中批量运行编码任务并解析 JSON 事件输出
- 在 Zed 等编辑器中接入 ACP agent 服务
- 定时执行代码审查或文档修复等无人值守任务

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L1: seek: a headless coding agent engine. One binary, driven over JSONL or ACP.
> L11: seek is one static Go binary, about a 6 MB download. It starts when something calls it, does the job and exits. The
> L3:  A headless coding agent engine. Start it from a script, a CI job, an editor or a dispatcher. It works in your repo 

## 星数曲线

```mermaid
xychart-beta
    title "whyiyhw/seek 星数(近 3 点)"
    x-axis ["2026-12-04", "2027-01-01", "2027-01-02"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-12-04 24 → 2027-01-02 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `23e473daab62` · [字段定义](../../DATASET.md)*
