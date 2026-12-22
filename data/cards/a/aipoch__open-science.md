# aipoch/open-science

⭐ 4,115 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/aipoch/open-science) · [官网](https://aipoch.com/open-science) · 组织维护 · 中文 README

**给科研人员的本地优先 AI 研究工作台，产出可复现研究记录**

一款本地优先、模型后端可替换的桌面研究工作台，覆盖 macOS/Windows/Linux。用户在项目中描述研究目标、附加文件并选择模型与审批模式，由 agent 执行任务并生成可溯源结果；支持 Python/R 执行、可扩展 skills、MCP 工具接入，以及导出 .science 研究包（含会话分支、文件版本与验证证据）供他人只读检视或 Fork 继续，还可将完成的会话生成为带旁白的 Research Film 并导出 HTML/MP4。安装途径包括官网安装包、winget、Homebrew 与 npm 全局包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 导出 .science 研究包：会话、文件版本与验证证据可溯源
- 通过 MCP 暴露 Core/Research/Literature 三个本地服务，接入外部 agent 客户端
- 内置 Python/R 执行的 Notebook，结果可发布为 Artifact
- Research Film 生成与本地/云端语音旁白，支持八种语言

## 适用场景

- 整理并分享附带证据链的研究结果给合作者
- 在本地桌面环境用可替换的模型后端运行研究 agent 工作流
- 把自己的 agent 通过 MCP 接入工作台操作研究项目
- 将完成的会话制作成可演示的研究影片

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3:  AIPOCH Open-Science is a local-first open-source AI research workbench for reproducible science, with flexible mode
> L126: 1. Click **New project**, open a session, and describe your research goal, inputs, and expected outputs.
> L165: Connecting registers the MCP adapter for the selected Profile. Use Core's `get_service_status`

## 星数曲线

```mermaid
xychart-beta
    title "aipoch/open-science 星数(近 25 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 3886 --> 5761
    line [5561, 5571, 5575, 5581, 5585, 5591, 5595, 5601, 5605, 5529, 5533, 5035, 5036, 5042, 4961, 4962, 4964, 4970, 4582, 4586, 4080, 4083, 4042, 4050, 4115]
```

2026-11-23 5,561 → 2026-12-22 4,115（-1,446）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `095995b85907` · [字段定义](../../DATASET.md)*
