# robbin/android-adb-control

⭐ 105 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/robbin/android-adb-control) · 个人维护 · 中文 README

**让编码 Agent 经 ADB 观察、操作并验证 Android 手机的技能**

一个纯指令型 Agent Skill，安装在 Pi、Codex、Claude Code、OpenCode 等编码 Agent 的技能目录中，指导 Agent 通过本地 adb 命令观察 UI、执行单步动作并验证结果。基础控制仅需 ADB 与已授权设备；自绘界面需截图加视觉模型，中文输入可选 ADBKeyboard。默认限制 30 次变更动作与 5 分钟预算，发送类操作需用户明确批准。非独立程序、非 MCP 服务器，明确排除绕过锁屏/验证码等用途。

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

- observe-act-verify 循环的纯指令技能，无独立二进制或后台进程
- 支持 Pi、Codex、Claude Code、OpenCode 四种宿主 Agent
- 默认执行预算上限：30 次设备变更动作与 5 分钟
- 发送类操作仅在用户明确批准后执行

## 适用场景

- 让 Agent 自动化复现手工测试步骤
- 通过自然语言指令导航和操作自己的手机
- 对授权设备执行低风险只读巡检任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: An instruction-only Agent Skill for Android phone control via ADB: observe the UI, perform one action, verify the re
> L19: This is a skill loaded by an existing coding agent—not a standalone binary, MCP server, or background daemon. Basic
> L25: |Agent|User-level directory|Invocation|

## 星数曲线

```mermaid
xychart-beta
    title "robbin/android-adb-control 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 104 --> 106
    line [105, 105]
```

2026-12-23 105 → 2026-12-26 105（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `6a8db9f005d1` · [字段定义](../../DATASET.md)*
