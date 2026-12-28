# wangyuahn/nori-code

⭐ 19 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/wangyuahn/nori-code) · 个人维护 · 中文 README

**多智能体持久会话的编程助手 CLI/工作区**

从 Kimi Code CLI (MIT) fork 而来的编程代理工作区，包含两个产品形态：Nori Code 终端 CLI/TUI 与 Nori Work Web/Electron 工作区。核心机制是常驻 Manager 会话向持久任务会话委派编码工作，任务代理以完成摘要（capsule）形式汇报，Manager 不读取完整执行记录。记忆以 Markdown 文件存储于项目与全局目录。README 声明项目已放弃（abandoned），维护者指向新仓库；早期的多代理讨论/群聊工作流已弃用并默认关闭。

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

- Manager 常驻会话创建/恢复任务会话并监督至完成
- 任务结果以完成/中断摘要 capsule 呈现给 Manager
- 记忆以 Markdown 文件+INDEX.md 存储于项目与全局目录
- 提供 CLI/TUI、Web 与 Electron 桌面三种入口

## 适用场景

- 在终端里通过 nori 命令启动编程代理任务
- 用常驻 Manager 会话拆分并跟踪多个编码任务
- 以 Electron 桌面应用管理工作区文件、Git 与终端

## 场景标签

`编码 Agent` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Nori is a coding-agent workspace forked from Kimi Code CLI (MIT). Nori Code is the terminal CLI/TUI; Nori Work is th
> L14: The Manager is a permanent conversation in Nori Work. Tell it what you want done; it can create a task conversation

## 星数曲线

```mermaid
xychart-beta
    title "wangyuahn/nori-code 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-03", "2026-12-14", "2026-12-28"]
    y-axis "stars" 17 --> 20
    line [19, 18, 19, 19]
```

2026-11-29 19 → 2026-12-28 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `c16ce9fcd0f8` · [字段定义](../../DATASET.md)*
