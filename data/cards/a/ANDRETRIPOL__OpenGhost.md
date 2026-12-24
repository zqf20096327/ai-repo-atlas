# ANDRETRIPOL/OpenGhost

⭐ 604 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ANDRETRIPOL/OpenGhost) · [官网](https://openghost.tech/) · 个人维护

**面向桌面用户的开源 AI 代理，带可视化绘图与内置浏览器**

OpenGhost 是运行于 Windows/macOS/Linux 的开源桌面 AI 代理应用，由自研代理引擎、浏览器工具与绘图引擎构成，仅依赖 Electron 与 Anthropic 官方 SDK。代理可执行命令、编辑文件、操作 git、驱动内置浏览器访问用户已登录的账户页面；回答以 40 余种可编辑图形（流程图、图表等）配合文本呈现。提供计划与步骤校验、例程任务、多层记忆与上下文压缩、技能扩展（Agent Skills/MCP/插件）、66 个云连接器，支持图像/视频/音频生成接入。当前为 v1.6.2 beta，提供三平台安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研绘图引擎：43 种图形类型，可交互编辑
- 内置浏览器代理：以编号元素读页、自行移动光标操作用户账户
- 计划-校验机制：步骤未通过测试/构建/读回检查不得关闭
- 扩展生态：66 个云连接器、Claude Code 插件、MCP 服务器、Agent Skills

## 适用场景

- 让代理解释概念并自动生成可编辑的示意图与图表
- 代理在浏览器中代为操作已登录的网站账户完成任务
- 设置定时例程在后台执行检查并汇报结果

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L28: OpenGhost is an open desktop agent for Windows, macOS and Linux. It runs commands, edits files, keeps git and works
> L38: - **The agent.** The loop, the tools (commands, files, git, web search, pages, PDFs, video frames), the approval ca
> L44: The app stands on two things only: Electron, which gives it a window, and Anthropic's official SDK, which talks to 

## 星数曲线

```mermaid
xychart-beta
    title "ANDRETRIPOL/OpenGhost 星数(近 22 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 272 --> 634
    line [302, 306, 307, 306, 305, 307, 315, 319, 325, 331, 405, 443, 477, 516, 533, 558, 565, 568, 588, 593, 595, 604]
```

2026-11-25 302 → 2026-12-24 604（+302）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a0864f1e451d` · [字段定义](../../DATASET.md)*
