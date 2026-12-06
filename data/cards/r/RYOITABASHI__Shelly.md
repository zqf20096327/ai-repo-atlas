# RYOITABASHI/Shelly

⭐ 78 · TypeScript · GPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/RYOITABASHI/Shelly) · [官网](https://ryoitabashi.github.io/) · 个人维护

**Android 端 AI 终端与 agent 运行时，带审批门**

运行在 Android 手机上的开源 AI 终端与 agent 运行时：底层是应用自有的 JNI PTY 终端，APK 内置 bash/git/Python 3/Node.js；上层接入 Codex CLI、Claude Code、API 服务与本地模型，agent 步骤与 MCP run/execute/write 调用经手机上的审批门确认后才执行。支持 AlarmManager 定时唤醒的无人值守 agent、Ask AI 引用终端报错、ClosePaw 集成操作其他应用。复用用户的 ChatGPT/Claude 订阅，无需单独付费 LLM API。仅支持 arm64、Android 7.0+，APK 约 700 MB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手机端真实终端（JNI PTY），内置 bash/git/Python 3/Node.js
- agent 步骤与 MCP 调用的手机端审批门与安全门
- 复用 ChatGPT/Claude 订阅，另支持 API 与本地模型
- AlarmManager 定时唤醒的无人值守 agent 与 A/B 对比评测示例

## 适用场景

- 只用手机运行 Codex/Claude Code 完成代码与文件任务
- 注册定时 agent 在手机上自动抓取论文并生成带引用的摘要
- 通过 ChatGPT 远程让手机上的 agent 操作其他 App
- 长按终端报错调用本地模型解释修复方案

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L9:  An open-source AI terminal and agent runtime that lives on the phone. No PC. No Termux. No cloud runner.
> L60:  You ask from your phone. Codex, Claude Code, and APIs & local models connect to Shelly, the execution hub on your 
> L62:  Shelly is the hub: AI services connect to it, commands and agent actions execute on the phone, and its approval ga

## 星数曲线

```mermaid
xychart-beta
    title "RYOITABASHI/Shelly 星数(近 9 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-02", "2026-12-06"]
    y-axis "stars" 65 --> 79
    line [66, 70, 73, 74, 75, 76, 77, 78, 78]
```

2026-11-06 66 → 2026-12-06 78（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `27a58e867d90` · [字段定义](../../DATASET.md)*
