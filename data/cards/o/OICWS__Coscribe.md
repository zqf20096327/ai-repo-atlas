# OICWS/Coscribe

⭐ 114 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/OICWS/Coscribe) · [官网](https://oicws.github.io/Coscribe/) · 个人维护 · 中文 README

**面向非技术用户的本地 Office 文档 AI 助手**

Windows 桌面应用（Electron 外壳 + Python 后端 + React 前端），面向非技术用户生成、编辑并校验 .docx/.xlsx/.pptx 与 PDF 文件。核心机制包括带只读工具的独立审阅者自检、多子代理分工、内置浏览器操作、可定时/事件触发的工作流，以及展示图表来源的 Dashboard 面板。模型可经 API key 使用托管服务，也可经 Ollama/LM Studio 本地推理；另提供可被其他 agent 调用的 MCP 服务器（PyPI 发布）。文档含 OfficeVal、SpreadsheetBench Verified、DocOps 三项基准的自测成绩。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 生成原生 .docx/.xlsx/.pptx，含图表、公式、修订与批注，并自检输出
- 独立审阅者以只读工具核对文档与脚本实际返回
- 支持托管 API 与 Ollama/LM Studio 本地模型，Anthropic/OpenAI/Gemini 直连及 OpenAI 兼容接口
- MCP 服务器可被 Claude Code、Codex 等 agent 调用，附插件市场

## 适用场景

- 不用写代码地创建和修改 Word、Excel、PowerPoint 文档
- 整理与重排已有 PDF（重排序、重新编号、扩展）
- 把重复性办公流程保存为定时或事件触发的工作流
- 让本地模型处理文档以保持数据在个人电脑上

## 场景标签

`AI 助手` `工作流自动化` `AI 写作` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A local assistant for office work that checks what it makes.
> L100:  🔌 Your models
> L85:  ✅ Checks its own work

## 星数曲线

```mermaid
xychart-beta
    title "OICWS/Coscribe 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 33 --> 122
    line [40, 41, 59, 61, 82, 108, 110, 111, 112, 113, 114, 115, 114, 115, 114, 114]
```

2026-12-03 40 → 2027-01-01 114（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0a43cd78f17c` · [字段定义](../../DATASET.md)*
