# Codara-Solutions/codara-studio

⭐ 97 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Codara-Solutions/codara-studio) · [官网](https://studio.codarasolutions.com) · 组织维护

**统一管理多个 AI 编码代理的桌面工作台**

基于 Electron 的桌面应用，将 Claude Code、Codex、Grok、Pi、Oh My Pi、Antigravity 六个编码代理 CLI 汇集在同一窗口，提供聊天/终端双视图、任务看板（依赖仓库内 .codara/verify.json 检查通过才移入 Done）、逐行变更评审、Git/GitHub 操作、内置浏览器预览与代理 MCP 操控、SSH 工作区与手机配对、定时/Git 事件触发的自动化。macOS 与 Windows 提供下载，Linux 需从源码构建 AppImage；运行依赖本机已安装的各代理 CLI。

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

- 一个窗口运行六个编码代理 CLI，Chat 与 Terminal 视图共享同一会话
- 任务看板由仓库内 verify.json 检查结果驱动状态流转
- 内置浏览器供代理通过 MCP 服务器打开页面、点击、截图并读取控制台
- 支持 SSH 工作区、手机配对访问与定时/Git 事件自动化

## 适用场景

- 同时监督多个编码代理并行处理不同任务
- 在看板上给代理派发任务并以仓库检查作为完成标准
- 在手机上跟进代理运行、处理终端与 PR
- 把重复性作业配置为按计划或 Git 事件自动执行

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Codara Studio is a desktop workspace for coding agents. Run Claude Code,
> L32: starting a second one. Studio runs the agent CLIs installed on your computer.
> L43:  existing agent through Studio's MCP server.

## 星数曲线

```mermaid
xychart-beta
    title "Codara-Solutions/codara-studio 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-26"]
    y-axis "stars" 69 --> 99
    line [71, 84, 97, 96, 97, 97]
```

2026-12-16 71 → 2026-12-26 97（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c3866e01e328` · [字段定义](../../DATASET.md)*
