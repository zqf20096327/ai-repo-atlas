# Mikedev115/Aetox-Harness

⭐ 155 · Go · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Mikedev115/Aetox-Harness) · [官网](https://mikedev115.github.io/Aetox-landing/) · 个人维护 · 中文 README

**让 AI 在本机真实终端/浏览器中执行任务的桌面 harness**

Aetox harness 是一个桌面应用环境，AI 在其中读取项目、规划步骤、使用真实终端与浏览器、写入文档或编辑代码，并在声明完成前自行检查（运行测试、读取语言服务器错误、打开生成的页面）。上下文架构将记忆拆分为带索引的节点，技能与 MCP 工具以名称形式驻留，按需加载正文；以技能（SKILL.md）、提示词（prompts/）、worker、房间等文件形式支持自定义扩展。通过 Microsoft Store、Windows 安装包、Scoop、便携 zip 或 Linux 渠道分发，模型由用户自备（账号登录、API key 或本地 LM Studio/Ollama）。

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

- 真实终端、浏览器、.docx/.xlsx/.pptx 写入器，完成前运行测试并如实报告未验证项
- 上下文按需加载：工具保留为索引与名称，token 成本最高降 10×，152 个 MCP 服务器待装
- 内置 61 个技能与 37 条 /commands，支持自定义 SKILL.md、提示词与 worker 打包
- 按语言页面标准生成文档（泰文印刷标准、GB/T 9704-2012 公文）并回读打印件校验

## 适用场景

- 让 AI 在真实项目里修 bug 并跑通项目自身测试后再交付
- 把会议录音转写为带时间戳的决定与行动项文件
- 按泰/中/英页面标准生成可打印的报价单、公文与报告
- 驱动浏览器做多竞品调研并产出 .xlsx 对比表

## 场景标签

`AI 助手` `语音识别` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Aetox harness is the environment that lets AI actually work on your computer — it reads the project, plans, then wor
> L91: |**3. Works step by step**|Edits files, writes migrations, runs commands, calls the MCP servers you connected, driv
> L77: 2. **Connect a model.** Open **Settings › Models** and sign in with ChatGPT, GitHub Copilot or OpenRouter, or paste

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `18b654a56c8c` · [字段定义](../../DATASET.md)*
