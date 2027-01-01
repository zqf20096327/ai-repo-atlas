# adlerqa/wardeniq

⭐ 25 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/adlerqa/wardeniq) · [官网](https://adlerqa.in/products/wardeniq) · 组织维护

**自托管 QA 平台：把需求文档和代码变成测试用例与覆盖分析**

面向测试团队的 AI 测试情报平台：读取 PRD/HLD/LLD 文档（PDF/DOCX/Markdown）或 Jira 工单，生成结构化测试用例（功能/E2E/API/非功能），并通过 LLM 将仓库的提交与 PR 映射到受影响的用例，输出 covered/partial/uncovered 判定、覆盖与自动化率仪表盘及 PDF 报告；支持回归周期管理与原子步骤复用。以单一 Docker 容器自托管，MIT 许可，需外部 MongoDB 与 LLM（可选全本地演示模式捆绑 MongoDB 与本地模型）。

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

- 从 PRD 文档或 Jira epic 生成 typed 测试用例套件
- Mind Map 深度分析：读取生产代码判定每个功能的覆盖状态并给出依据文件
- 仪表盘汇总各项目覆盖率、自动化率，支持按功能导出 PDF 报告
- 支持 Ollama/OpenAI/Anthropic/Gemini/Mistral/Groq/Bedrock 等多种模型

## 适用场景

- 上传 PRD 后生成并维护结构化测试用例库
- 检查 AI 生成的代码是否实现了需求文档要求
- 基于 Jira 工单统计哪些需求行尚无测试覆盖
- 为版本发布组建回归测试周期并跟踪状态

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L9: > **QC for AI-built software.** Point wardenIQ at your requirement docs or Jira tickets
> L26: Upload a PRD, wardenIQ generates a grounded test suite
> L62: |Runs|Hosted service|Self-hosted, MIT, any model (Ollama, OpenAI, Anthropic, Gemini, Mistral, Groq, Bedrock)|

## 星数曲线

```mermaid
xychart-beta
    title "adlerqa/wardeniq 星数(近 9 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-27", "2027-01-01"]
    y-axis "stars" 17 --> 26
    line [18, 19, 20, 21, 22, 23, 24, 25, 25]
```

2026-12-02 18 → 2027-01-01 25（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `799d4d5204fc` · [字段定义](../../DATASET.md)*
