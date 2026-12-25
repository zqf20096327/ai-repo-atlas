# adlerqa/wardeniq

⭐ 24 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/adlerqa/wardeniq) · [官网](https://adlerqa.in/products/wardeniq) · 组织维护

**给 QA 团队从需求文档和代码变更生成测试用例与覆盖分析**

面向 QA 流程的开源测试智能平台：读取 PRD/HLD/LLD 文档或 Jira 票据，生成功能、E2E、API 与非功能类测试用例，并持续将代码库的 commit/PR 映射到受影响的用例，输出 covered/partial/uncovered 判定与覆盖地图。用例由原子步骤构成、可去重与版本化；支持构建回归周期与生成 PDF 报告。以单容器自托管交付，MIT 许可，可接云端 MongoDB+托管 LLM 或本地 MongoDB+本地模型的全离线演示模式。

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

- 从 PRD/Jira 生成 Functional/E2E/API/非功能测试用例，附成本估算
- Mind Map 深度分析：读取实际代码，逐功能判定覆盖状态并列出所读文件
- 原子步骤构成的用例库，自动合并重复项并支持文档版本化
- 全离线演示模式：内置 MongoDB 与本地模型，无需 API key

## 适用场景

- 上传需求文档后自动生成结构化测试套件
- 检查 LLM 或团队成员写的代码是否符合需求
- 为版本发布挑选用例构建回归测试周期
- 在团队内追踪各项目的覆盖率与自动化率

## 场景标签

`RAG` `代码审查` `文档解析` · 领域:编码与开发

## 证据(README 行号)

> L9: > **QC for AI-built software.** Point wardenIQ at your requirement docs or Jira tickets
> L26:  Create a project, attach a PRD, and wardenIQ generates a typed test suite from it — functional, E2E, API and non-f
> L60: |Runs|Hosted service|Self-hosted, MIT, any model (Ollama, OpenAI, Anthropic, Gemini, Mistral, Groq, Bedrock)|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0a3a063a0a3a` · [字段定义](../../DATASET.md)*
