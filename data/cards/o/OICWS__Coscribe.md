# OICWS/Coscribe

⭐ 115 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/OICWS/Coscribe) · [官网](https://oicws.github.io/Coscribe/) · 个人维护 · 中文 README

**面向非技术用户的本地 Office 办公 AI 助手**

运行在用户 PC 上的办公助手：可创建、编辑、校验 .docx/.xlsx/.pptx 与 PDF 文件，支持本地模型（Ollama/LM Studio）或托管 API 两种推理方式，并自带浏览器面板、定时工作流、审计日志与多档权限模式。内置只读校验器逐页检查生成结果，公共基准分数在 README 中列出。Windows 提供便携版桌面应用，也提供 MCP 服务器供其他 agent 调用，后端 Python + React，前端 npm 构建。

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

- 生成原生 .docx/.xlsx/.pptx（原生图表、公式、修订与批注），并逐页渲染自检
- MCP 独立服务器可供其他 agent 读写 PDF/PPT 并校验 Dashboard 来源
- 支持本地模型（Ollama/LM Studio）或多家托管 API，一键测试模型
- 工作流可按计划/文件到达/事件触发，每轮运行输出报告

## 适用场景

- 让 AI 帮我制作和修改 Word/Excel/PPT 办公文档
- 把重复的办公室流程保存为定时自动工作流
- 在不上传数据的前提下用本地模型处理公司文件

## 场景标签

`AI 助手` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A local assistant for office work that checks what it makes.
> L44: 3. The optional tour ends in **Settings › Providers**. Add a hosted provider with its API key
> L96:  🔌 Your models

## 星数曲线

```mermaid
xychart-beta
    title "OICWS/Coscribe 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-23", "2026-12-26"]
    y-axis "stars" 33 --> 122
    line [40, 41, 59, 61, 82, 108, 110, 111, 112, 113, 114, 115]
```

2026-11-27 40 → 2026-12-26 115（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `2b4baf4cc77e` · [字段定义](../../DATASET.md)*
