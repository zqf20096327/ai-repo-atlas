# Sh1fuIs/E.A.S.Y-J.A.R.V.I.S

⭐ 3 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/Sh1fuIs/E.A.S.Y-J.A.R.V.I.S) · [官网](https://github.com/Sh1fuIs/E.A.S.Y-J.A.R.V.I.S/releases/latest) · 个人维护

**Windows 屏幕顶部悬浮岛式 AI 个人助理，执行用户任务**

悬浮于 Windows 屏幕顶部（形似灵动岛）的个人 AI 助理：用户用自然语言输入任务，通过 Gemini API 进行网络检索、制定步骤并逐步执行，可打开网站与应用、读写文件、生成并运行 PowerShell/Python 命令。不可逆操作（发送消息、运行命令、修改文件）需用户在悬浮岛点击确认；文件修改前展示 Old/New 对比并先备份。仅支持 Windows 10/11，需免费的 Gemini API key，提供安装包与便携 ZIP 两种分发方式。许可证为 PolyForm Noncommercial，仅限非商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检索→规划→执行的任务循环，逐步在悬浮岛展示进度
- 不可逆操作需点击确认，文件改动有备份与回收站保护
- Task history 可搜索并可一键重跑，Autopilot 可信任常用应用
- 免费 Gemini 配额跟踪与 Flash/Flash-Lite 自动切换

## 适用场景

- 自然语言让助手代为搜索资料并打开网页
- 自动起草 WhatsApp/Gmail 消息，确认后发送
- 生成并运行 PowerShell 命令查看系统信息
- 在记事本等应用中自动创建或编辑文件

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **A tiny personal assistant that floats at the top of your Windows screen.**
> L25: - **Research → plan → act.** Jarvis searches the web for what it needs, plans the steps and carries them out, check
> L107: Gemini runs in a loop. It **researches** with web search and by reading pages, **plans**, then **acts** with tools

## 星数曲线

```mermaid
xychart-beta
    title "Sh1fuIs/E.A.S.Y-J.A.R.V.I.S 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-07 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `ade8a77cb8fa` · [字段定义](../../DATASET.md)*
