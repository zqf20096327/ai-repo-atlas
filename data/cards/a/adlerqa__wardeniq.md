# adlerqa/wardeniq

⭐ 25 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/adlerqa/wardeniq) · [官网](https://adlerqa.in/products/wardeniq) · 组织维护

**给 QA/测试团队：从需求文档生成测试用例并核查代码覆盖**

开源测试智能平台：读取 PRD/HLD/LLD 文档或 Jira 工单，生成功能/E2E/API/非功能四类测试用例，再分析代码仓库，将提交与 PR 映射到受影响的用例并按 covered/partial/uncovered 判定覆盖情况；支持回归周期管理、原子步骤复用、文档版本化与 PDF 报告。以单容器自托管运行，可接云端 MongoDB 与托管 LLM，也提供内置 MongoDB 与本地模型的全本地演示模式，模型后端可配置。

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

- 从 PRD/PDF/DOCX/Markdown 或 Jira epic 生成类型化测试用例
- LLM 分析真实生产代码，判定每功能 covered/partial/uncovered 并给出依据文件
- 原子步骤构建用例，跨功能去重合并、一次编辑全局更新
- 全本地演示模式：内置 MongoDB 与本地模型，无需云账号与 API key

## 适用场景

- 根据产品需求文档批量生成测试用例并评估覆盖缺口
- CI 中检查合并的 PR 覆盖了哪些需求用例
- 基于选定用例构建发布回归测试周期

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: > **QC for AI-built software.** Point wardenIQ at your requirement docs or Jira tickets
> L44: wardenIQ is a single lightweight app container — it doesn't bundle MongoDB into the
> L62: |Runs|Hosted service|Self-hosted, MIT, any model (Ollama, OpenAI, Anthropic, Gemini, Mistral, Groq, Bedrock)|

## 星数曲线

```mermaid
xychart-beta
    title "adlerqa/wardeniq 星数(近 9 点)"
    x-axis ["2026-11-29", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-27", "2026-12-28"]
    y-axis "stars" 17 --> 26
    line [18, 19, 20, 21, 22, 23, 24, 25, 25]
```

2026-11-29 18 → 2026-12-28 25（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `cde425635304` · [字段定义](../../DATASET.md)*
