# ANDRETRIPOL/OpenGhost

⭐ 604 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ANDRETRIPOL/OpenGhost) · [官网](https://openghost.tech/) · 个人维护

**跨平台桌面 AI agent，边解释边画图辅助学习工作**

面向 Windows/macOS/Linux 的开源桌面 agent 应用：用户给出目标后，agent 可运行命令、读写文件、操作 git，并在自带浏览器中打开页面、点击、输入，用用户已登录的账号完成任务。其特点是将回答与可视化结合，内置绘图引擎支持 43 类图示（流程图、曲线、行程等）且可直接编辑。自研 agent 循环、浏览器工具与渲染层，仅依赖 Electron 与 Anthropic 官方 SDK；支持多记忆层、定时例程、技能格式与多平台安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研绘图引擎：43 类图示随回答生成，可在原地编辑布局与源码
- 自带浏览器面板，agent 在用户登录账号内操作页面（自有 MCP 服务）
- 多 agent 并行：mini chat agent 与主 chat agent 协同工作
- 计划-验证机制：步骤完成前自动跑测试/构建/检查，未通过不关闭

## 适用场景

- 让 agent 替我操作网页账号完成信息收集整理
- 学习概念时获得带图表和示意图的解释
- 给一个多步骤目标让 agent 自主规划并验证完成
- 设置定时例程在后台盯价格或每日检查

## 场景标签

`AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L31: OpenGhost is an open desktop agent for Windows, macOS and Linux. It runs commands, edits files, keeps git and works
> L41: - **The agent.** The loop, the tools (commands, files, git, web search, pages, PDFs, video frames), the approval ca
> L47: The app stands on two things only: Electron, which gives it a window, and Anthropic's official SDK, which talks to 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `983cf8c047ea` · [字段定义](../../DATASET.md)*
