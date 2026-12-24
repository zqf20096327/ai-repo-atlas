# Mikedev115/Aetox-Harness

⭐ 154 · Go · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/Mikedev115/Aetox-Harness) · [官网](https://mikedev115.github.io/Aetox-landing/) · 个人维护 · 中文 README

**让 AI agent 在本机真实终端/浏览器/项目中执行任务的桌面环境**

Aetox harness 是一个桌面端 agent 运行环境，提供真实终端、浏览器、文件编辑器、git 与语言服务器，agent 按读取→计划→执行→自检→汇报的流程完成多步任务，完成后运行项目自身测试并声明未能验证的部分。上下文按节点与索引拆分，技能与 MCP 工具仅保留名称，按需加载，以降低 token 开销；自带 62 个技能、37 个 /commands 与 152 个 MCP 服务器条目。数据留在本机，模型由用户自行接入（OpenRouter、ChatGPT、GitHub Copilot 登录、密钥或本地 LM Studio/Ollama）。支持 Windows 10+ 与 Linux（Ubuntu 22.04+/Debian 12+），x64，免费使用。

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

- 上下文渐进披露：技能/工具/记忆按需加载，工具 token 成本最高降 10×
- 真实浏览器、终端与 .docx/.xlsx/.pptx 写入器，任务完成后自运行测试
- 多语言公文排版（TH Sarabun New、GB/T 9704-2012 等）并回读打印文件校验
- 自定义技能（SKILL.md）、prompts、worker 与打包分发机制

## 适用场景

- 让 agent 在真实项目里改代码并跑测试直到通过
- 把会议录音转写为带时间戳和行动项的文件
- 生成符合泰国/中文/英文公文标准的可打印文档
- 驱动浏览器做多站调研并输出对比表格

## 场景标签

`AI 助手` `GUI 自动化` `编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Aetox harness is the environment that lets AI actually work on your computer — it reads the project, plans, then wor
> L77: 2. **Connect a model.** Open **Settings › Models** and sign in with ChatGPT, GitHub Copilot or OpenRouter, or paste
> L196: - Skills and specialised commands: 62 skills and 37 `/commands` ship with it, and the system names them — a line

## 星数曲线

```mermaid
xychart-beta
    title "Mikedev115/Aetox-Harness 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-23", "2026-12-24"]
    y-axis "stars" 128 --> 157
    line [130, 140, 141, 142, 144, 145, 148, 150, 152, 153, 154, 155]
```

2026-11-25 130 → 2026-12-24 155（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ba95c118c302` · [字段定义](../../DATASET.md)*
