# Mikedev115/Aetox-Harness

⭐ 153 · Go · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/Mikedev115/Aetox-Harness) · [官网](https://mikedev115.github.io/Aetox-landing/) · 组织维护 · 中文 README

**让 AI 在本地真实终端/浏览器/项目里执行任务的桌面 Agent 环境**

Aetox harness 是一个运行在用户电脑上的 AI Agent 工作环境：Agent 读取项目、规划步骤，通过真实终端、真实浏览器操作文件、文档与代码，并在声明完成前运行项目自身测试与语言服务器检查结果。上下文按节点拆分并建索引，技能与 MCP 工具仅保留名称、按需加载，以降低每次请求的 token 开销。提供 Assistant（文件/文档/网页）与 Code（项目文件夹）两种模式，支持接入 ChatGPT、GitHub Copilot、OpenRouter 或本地模型（LM Studio/Ollama），数据保留在本地。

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

- 分步执行并自检：运行测试、读取语言服务器错误、回放生成的页面
- 上下文架构：记忆分节点索引、61 个技能与 37 个命令仅按需加载，MCP 服务器以名称形式待装
- 多语言文档排版：泰语 Sarabun 标准、中文 GB/T 9704-2012 公文、英文报告模板，并回读打印结果校验
- 按项目记忆编码模式与团队约定，支持自定义 SKILL.md 技能、prompts/ 命令与打包分发

## 适用场景

- 让 Agent 在真实项目里修 bug 并运行测试验证
- 把会议录音整理成带时间戳和负责人的行动项文档
- 驱动浏览器做多站点调研并输出对比表格或 xlsx
- 生成符合泰/中/英排版标准的报价单与公文

## 场景标签

`AI 助手` `GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Aetox harness is the environment that lets AI actually work on your computer — it reads the project, plans, then wor
> L77: 2. **Connect a model.** Open **Settings › Models** and sign in with ChatGPT, GitHub Copilot or OpenRouter, or paste
> L91: |**3. Works step by step**|Edits files, writes migrations, runs commands, calls the MCP servers you connected, driv

## 星数曲线

```mermaid
xychart-beta
    title "Mikedev115/Aetox-Harness 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-19"]
    y-axis "stars" 124 --> 155
    line [126, 127, 129, 130, 140, 141, 142, 144, 145, 148, 150, 152, 153, 153]
```

2026-11-20 126 → 2026-12-19 153（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9b884a191295` · [字段定义](../../DATASET.md)*
