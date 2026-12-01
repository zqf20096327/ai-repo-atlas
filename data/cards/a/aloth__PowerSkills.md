# aloth/PowerSkills

⭐ 53 · PowerShell · MIT · 推送 2026-11-07 · [GitHub](https://github.com/aloth/PowerSkills) · [官网](https://github.com/aloth/PowerSkills#readme) · 个人维护

**给 Windows 上的 AI agent 提供 PowerShell 结构化技能工具箱**

面向构建 AI agent 的开发者的 Windows 能力工具集：将 Outlook 邮件日历（COM）、Microsoft 365（Work IQ CLI，覆盖邮件/日历/Teams/SharePoint/OneDrive）、Edge 浏览器（CDP 协议）、桌面（截图/窗口/按键）与系统（shell/进程）封装为独立 PowerShell 技能，每项技能带 SKILL.md 供 agent 自发现，所有命令输出统一 JSON 结构。要求 Windows 10/11 与 PowerShell 5.1+，无额外依赖；browser 技能需 Edge 开启远程调试端口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个技能（outlook/workiq/browser/desktop/system）各自独立可调用
- 所有命令返回统一信封的 JSON 输出
- 每个技能附 SKILL.md，支持 agent 结构化能力发现
- 支持 npx skills add 或 git clone 两种安装方式

## 适用场景

- 让 agent 代收发 Outlook 邮件与管理日历
- 通过 CDP 自动化 Edge 浏览器操作
- 为 agent 提供截图、窗口与按键等桌面控制能力
- 在 agent 流程中执行 shell 命令并获取系统信息

## 场景标签

`浏览器自动化` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: Windows capabilities for AI agents — Outlook, Edge browser, desktop automation, and shell commands as structured JS
> L119: Each skill has a `SKILL.md` with action documentation. Point your agent to `skills/<name>/SKILL.md` for structured

## 星数曲线

```mermaid
xychart-beta
    title "aloth/PowerSkills 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-23", "2026-12-01"]
    y-axis "stars" 46 --> 54
    line [47, 48, 47, 49, 50, 52, 53, 53]
```

2026-10-29 47 → 2026-12-01 53（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `d7a0dfbf7c4e` · [字段定义](../../DATASET.md)*
