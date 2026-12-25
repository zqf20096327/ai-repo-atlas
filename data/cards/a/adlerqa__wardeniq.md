# adlerqa/wardeniq

⭐ 24 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/adlerqa/wardeniq) · [官网](https://adlerqa.in/products/wardeniq) · 组织维护

**从需求文档生成测试套件并核查代码覆盖的 QA 平台**

面向 QA 团队的开源测试智能平台：上传 PRD/HLD/LLD 文档后生成 Functional/E2E/API/非功能四类测试用例，再持续监控代码仓库，用 LLM 将 commit/PR 映射到受影响的用例，输出 covered/partial/uncovered 判定及证据文件；支持用原子步骤构建可复用用例、文档版本化、回归周期跟踪、覆盖率仪表盘与 PDF 报告。以单个 Docker 容器部署，需外接 MongoDB 与 LLM 后端，也提供捆绑 MongoDB 与本地模型的一体化本地试用模式。README 仅报告了一次试点数据，明确声明质量测量仍在路线图上。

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

- 从 PRD/HLD/LLD（PDF/DOCX/Markdown）生成四类测试用例，可调数量与比例
- LLM 将 commit/PR 映射到受影响用例并判定 covered/partial/uncovered，附读取的文件证据
- 原子步骤构建用例，跨功能去重合并，支持文档版本化保留有效用例
- 自托管 MIT 许可，模型可选（Ollama、OpenAI、Bedrock 等）

## 适用场景

- 根据需求文档为 AI 生成的代码建立结构化测试套件
- 持续监控代码变更对需求覆盖的影响并发现缺口
- 从选定用例构建回归测试周期并跟踪状态
- 通过仪表盘汇总各项目的覆盖率与自动化率

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L23:  Create a project, attach a PRD, and wardenIQ generates a typed test suite from it — functional, E2E, API and non-f
> L57: |Runs|Hosted service|Self-hosted, MIT, any model (Ollama, OpenAI, Anthropic, Gemini, Mistral, Groq, Bedrock)|

## 星数曲线

```mermaid
xychart-beta
    title "adlerqa/wardeniq 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 16 --> 25
    line [17, 18, 19, 20, 21, 22, 23, 24, 24]
```

2026-11-26 17 → 2026-12-25 24（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c1cb79390972` · [字段定义](../../DATASET.md)*
