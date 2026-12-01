# RYOITABASHI/Shelly

⭐ 77 · TypeScript · GPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/RYOITABASHI/Shelly) · [官网](https://ryoitabashi.github.io/) · 个人维护

**在 Android 手机上运行 Codex/Claude Code 的 AI 终端与 agent 运行时**

面向 Android 的开源 AI 终端与 agent 执行枢纽：内置应用自有 JNI PTY 终端，APK 内捆绑 bash/git/Python 3/Node.js，可在手机上直接运行 Codex CLI 与 Claude Code；通过 MCP 接入外部 agent，所有需审批的 run/execute/write 调用经手机端审批门控制，ChatGPT 无法自行批准手机操作。支持定时 agent（AlarmManager 唤醒、息屏运行）、本地 LLM、API provider 连接，并可经 ClosePaw 集成操作其他 App。需 arm64、Android 7.0+，APK 约 700 MB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手机端审批门控制 agent 步骤与 MCP run/execute/write 调用
- 应用自有 JNI PTY 原生运行 Codex CLI，无需 Termux/proot
- 定时 agent 息屏自动运行，输出带来源引用
- 错误长按 Ask AI 引用至本地模型解释

## 适用场景

- 在没有 PC 时用手机做开发与研究任务
- 让 Codex 与 Claude Code 在同一手机上协作编码与互审
- 注册每日定时 agent 自动收集资料并写入笔记
- 长按终端报错直接询问本地 AI 获取修复建议

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9:  An open-source AI terminal and agent runtime that lives on the phone. No PC. No Termux. No cloud runner.
> L60:  You ask from your phone. Codex, Claude Code, and APIs & local models connect to Shelly, the execution hub on your 
> L62:  Shelly is the hub: AI services connect to it, commands and agent actions execute on the phone, and its approval ga

## 星数曲线

```mermaid
xychart-beta
    title "RYOITABASHI/Shelly 星数(近 10 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-28", "2026-12-01"]
    y-axis "stars" 65 --> 78
    line [67, 68, 66, 70, 73, 74, 75, 76, 77, 77]
```

2026-10-29 67 → 2026-12-01 77（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `916b409fa645` · [字段定义](../../DATASET.md)*
