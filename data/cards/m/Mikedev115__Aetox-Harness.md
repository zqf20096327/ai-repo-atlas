# Mikedev115/Aetox-Harness

⭐ 153 · Go · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/Mikedev115/Aetox-Harness) · [官网](https://mikedev115.github.io/Aetox-landing/) · 个人维护 · 中文 README

**让 AI agent 在本机真实终端/浏览器中完成任务的桌面工作台**

Aetox harness 是一个让 AI 在用户电脑上实际操作的桌面环境：读取项目、规划步骤，通过真实终端、真实浏览器执行，直接写出文档与代码文件，并在报告完成前运行项目自身测试自检。支持 Assistant（文件/文档/网页）与 Code（项目文件夹）两种模式，记忆按项目分节点索引，skills 与 MCP 工具以名称+摘要形式按需加载（progressive disclosure），附带 63 个 skills、37 个 /commands 与 152 个 MCP 服务器目录。自带 Thai/English/Chinese 三语公文排版模板与电子表格写入器。模型自带（BYOM），数据留在本机。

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

- 五步执行流程：读取→规划→逐步执行→自检（运行测试/浏览器点验）→如实报告
- 上下文按需加载：工具与技能仅以名称进提示词，细节任务打开时才载入
- 内置 Thai（TH Sarabun New）、English、Chinese GB/T 9704-2012 三语公文排版与 .docx/.xlsx/.pptx 写入器
- BYOM：可登录 ChatGPT、GitHub Copilot、OpenRouter 或连接本机 LM Studio/Ollama

## 适用场景

- 让 agent 在真实项目里改 bug 并跑测试验证后才交付
- 把会议录音转写整理成带时间点与负责人的行动项文件
- 按各国公文标准生成可打印的报价单/报告/函件
- 构建多步网页调研任务并输出对比表格 .xlsx

## 场景标签

`GUI 自动化` `AI 助手` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: Aetox harness is the environment that lets AI actually work on your computer — it reads the project, plans, then wor
> L77: 2. **Connect a model.** Open **Settings › Models** and sign in with ChatGPT, GitHub Copilot or OpenRouter, or paste
> L159: - **Hands.** A real browser with its own tabs and profile, a real terminal, real writers for `.docx`, `.xlsx` and

## 星数曲线

```mermaid
xychart-beta
    title "Mikedev115/Aetox-Harness 星数(近 13 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-21"]
    y-axis "stars" 125 --> 155
    line [127, 129, 130, 140, 141, 142, 144, 145, 148, 150, 152, 153, 153]
```

2026-11-22 127 → 2026-12-21 153（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `6b168cb7d9b8` · [字段定义](../../DATASET.md)*
