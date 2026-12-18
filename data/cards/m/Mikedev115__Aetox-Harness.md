# Mikedev115/Aetox-Harness

⭐ 153 · Go · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/Mikedev115/Aetox-Harness) · [官网](https://mikedev115.github.io/Aetox-landing/) · 个人维护 · 中文 README

**让 AI agent 在本地电脑真实终端/浏览器中执行任务的桌面环境**

Aetox harness 是一个桌面/CLI 形式的 agent 运行环境：读取项目文件后，通过真实终端、真实浏览器、语言服务器与 git 逐步执行任务，运行项目自带测试后再报告结果。上下文按节点索引管理，技能与 MCP 工具按名称挂载，仅在任务需要时加载完整上下文。模型由用户自备，可接入 ChatGPT、GitHub Copilot、OpenRouter 或本地 LM Studio/Ollama；数据保留在用户机器上。提供 Windows 安装包、Scoop、便携 zip 与 Linux 版本。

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

- 真实终端、浏览器、git 与语言服务器中逐步执行并自检任务结果
- 上下文索引架构：工具按名称挂载，按需加载，工具 token 成本最高降 10×
- 支持 SKILL.md 自定义技能、prompts/ 目录自定义命令与打包分发
- 按语言标准生成文档（TH Sarabun/GB/T 9704-2012 等）并读写既有 .xlsx/.docx/.pptx 文件

## 适用场景

- 让 agent 在项目文件夹里改代码、跑测试、修 bug
- 把会议录音转写并整理成带时间点的纪要文件
- 让 agent 操作浏览器做调研并输出对比表格或 .xlsx
- 按泰国/中国/英语公文标准生成可打印的报价单与公文

## 场景标签

`AI 助手` `编码 Agent` `语音识别` · 领域:编码与开发

## 证据(README 行号)

> L7: Aetox harness is the environment that lets AI actually work on your computer — it reads the project, plans, then wor
> L77: 2. **Connect a model.** Open **Settings › Models** and sign in with ChatGPT, GitHub Copilot or OpenRouter, or paste
> L61:  Windows 10+ · Linux (Ubuntu 22.04+, Debian 12+) · x64 · Free to use · Bring your own model, or run one locally for

## 星数曲线

```mermaid
xychart-beta
    title "Mikedev115/Aetox-Harness 星数(近 15 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-18"]
    y-axis "stars" 123 --> 155
    line [125, 126, 127, 129, 130, 140, 141, 142, 144, 145, 148, 150, 152, 153, 153]
```

2026-11-19 125 → 2026-12-18 153（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `138bfb254853` · [字段定义](../../DATASET.md)*
