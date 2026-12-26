# wangyuahn/nori-code

⭐ 19 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/wangyuahn/nori-code) · 个人维护 · 中文 README

**多 agent 编码助手工作区：Manager 分派任务会话并跟进完成**

基于 Kimi Code CLI (MIT) fork 的编码 agent 工作区，含两个产品形态：Nori Code（终端 CLI/TUI）与 Nori Work（Web 与 Electron 工作区）。核心机制是常驻 Manager 会话创建、恢复并监督任务会话，任务会话作为编码 agent 编辑项目、运行工具与测试，结果以摘要胶囊回传；记忆以 Markdown 文件存储于项目与全局目录。需要 Node.js >=24.15.0，模型通过 /login 或 /provider 配置。原有部门协作工作流已标记弃用并默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Manager 常驻会话分派与监督任务会话，完成/中断/失败均上报
- 记忆以普通 Markdown 文件存储（项目级/共享/Manager 三层，含 INDEX.md）
- TUI 与 Web/Electron 工作区访问同一批会话
- 保留上游 MCP、Skills、Hooks、Plugins、Cron 等功能

## 适用场景

- 在终端用 TUI 驱动编码 agent 修改项目并跑测试
- 通过 Manager 会话把多项开发任务分派给持久任务会话
- 用 Electron 桌面端集中查看文件、Git、浏览器与终端工具面板

## 场景标签

`编码 Agent` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Nori is a coding-agent workspace forked from Kimi Code CLI (MIT). Nori Code is the terminal CLI/TUI; Nori Work is th
> L14: The Manager is a permanent conversation in Nori Work. Tell it what you want done; it can create a task conversation
> L16: Task conversations are the coding agents: they inspect and edit their assigned project, run tools and tests, and re

## 星数曲线

```mermaid
xychart-beta
    title "wangyuahn/nori-code 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-14", "2026-12-26"]
    y-axis "stars" 17 --> 20
    line [19, 18, 19, 19]
```

2026-11-27 19 → 2026-12-26 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `e1b94506a415` · [字段定义](../../DATASET.md)*
