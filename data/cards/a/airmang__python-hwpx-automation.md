# airmang/python-hwpx-automation

⭐ 73 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/airmang/python-hwpx-automation) · [官网](https://pypi.org/project/hwpx-mcp-server/) · 个人维护 · 中文 README

**给 AI 代理读写 HWPX 文档能力的 MCP 服务器与自动化库**

在 python-hwpx 引擎之上提供 HWPX 实务自动化的 Python 包：按名字标签填充表单并保留原格式、从 Markdown/JSON 规格生成甘特图与预算表的报告、邮件合并批量生成证书，以及页数、数字、用语、打印质量等只读检查。通过 MCP 服务器接入 Claude Code、Codex 等代理，也提供 hwpx CLI 和 Python API；另含 LocalTask API 用 Ollama/OpenAI 兼容本地模型从备忘录抽取表单值，保存前需人工审核。无需安装 Hancom Office 即可在 Windows/macOS/Linux 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 服务器/插件接入 AI 代理操作本地 HWPX 文档
- 表单填充仅改动空白栏，保存后验证允许的变更范围
- 从 Markdown 与 JSON 规格自动计算并生成报告文档
- LocalTask API 使用本地小型模型抽取表单值，保存前需人工审核

## 适用场景

- 教育机构在保持官方格式不变的情况下自动填写申请/计划表格
- 将会议备忘录转换为官方报告格式的 HWPX 文档
- 从 CSV/Excel 名册批量生成证书
- 发送前检查文档中的个人信息和页数/打印问题

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L49: ### 3. Claude · Codex · ChatGPT에게 한/글 업무 맡기기
> L70: python-hwpx가 HWPX 공개 표준(OWPML, KS X 6101)에 맞춰 문서를 읽고 쓰는 엔진이라면,
> L219: ## MCP 서버

## 星数曲线

```mermaid
xychart-beta
    title "airmang/python-hwpx-automation 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-22", "2027-01-02"]
    y-axis "stars" 70 --> 74
    line [71, 72, 73, 73]
```

2026-12-03 71 → 2027-01-02 73（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4112724519bc` · [字段定义](../../DATASET.md)*
