# Mikedev115/Aetox-Harness

⭐ 155 · Go · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Mikedev115/Aetox-Harness) · [官网](https://mikedev115.github.io/Aetox-landing/) · 个人维护

**让 AI 代理在本地真实终端与浏览器中执行任务的桌面环境**

Aetox harness 是一个桌面运行环境：AI 读取项目、规划步骤，通过真实终端、浏览器和文件编辑器执行文档撰写、表格处理与代码修改，并在报告完成前运行项目自身的测试与语言服务器检查结果。上下文架构将记忆拆分为带索引的节点，技能与 MCP 工具以名称形式驻留，按需加载完整上下文；内置 64 个技能、37 个命令与 152 个 MCP 服务器条目。支持接入 ChatGPT、GitHub Copilot、OpenRouter 或本地 LM Studio/Ollama。提供 Windows 安装包与 CLI，要求 Windows 10+ 或 Linux（Ubuntu 22.04+、Debian 12+）x64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 真实终端、浏览器、编辑器与 git 集成，逐步执行并自检
- 上下文按需加载：记忆节点索引、工具与技能按名驻留
- 按 TH/EN/ZH 页面标准生成文档并回读打印文件校验
- 支持 SKILL.md 自定义技能、prompts/ 命令与团队/房间扩展

## 适用场景

- 让代理读项目、改代码并跑通项目测试后再交付
- 录制会议音频后生成带时间点与行动项的纪要文件
- 按各国公文标准生成可直接打印的报价单/函件
- 驱动浏览器做多站点调研并输出对比表格

## 场景标签

`GUI 自动化` `AI 助手` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L7: Aetox harness is the environment that lets AI actually work on your computer — it reads the project, plans, then wor
> L75: 1. **Install** from the Microsoft Store or with the installer above. Pick one channel and stay with it: the Store
> L77: 2. **Connect a model.** Open **Settings › Providers** and sign in with ChatGPT, GitHub Copilot or OpenRouter, or pa

## 星数曲线

```mermaid
xychart-beta
    title "Mikedev115/Aetox-Harness 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 140 --> 156
    line [141, 142, 144, 145, 148, 150, 152, 153, 154, 155, 154, 155]
```

2026-11-27 141 → 2026-12-26 155（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `d81779e31106` · [字段定义](../../DATASET.md)*
