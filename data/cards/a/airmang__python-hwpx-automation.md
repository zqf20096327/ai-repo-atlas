# airmang/python-hwpx-automation

⭐ 73 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/airmang/python-hwpx-automation) · [官网](https://pypi.org/project/hwpx-mcp-server/) · 个人维护 · 中文 README

**给 AI agent 读写校验本地 HWPX 文档的 MCP 服务器**

基于 python-hwpx 引擎的 HWPX 文档自动化包：按名称标签填表单并保留原格式、用 Markdown/JSON 规格生成带甘特图与预算表的 HWPX、邮件合并批量生成证书，并提供页面溢出、数字验算、用词与打印质量等只读检查。通过 pip 安装后可注册为 MCP 服务器供 Claude Code、Codex 等客户端调用，也提供 hwpx CLI 与 Python API。可在无 Hancom Office 的 Windows/macOS/Linux 上运行；含本地小模型（如 Ollama Gemma）草拟填值、人工审批后才落盘的 LocalTask 流程。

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

- 名称标签定位空格填表，保存后校验仅允许的变更范围
- Markdown 与 document_plan.v1 JSON 编译为原生表格/图形 HWPX
- MCP 服务器可注册到 Claude Desktop、VS Code、Gemini CLI、Cursor 等客户端
- LocalTask 配合 Ollama/OpenAI 兼容服务器本地小模型填值，预览审批后另存新副本

## 适用场景

- 不动原格式，批量填机构发来的申请表/计划书
- 用 CSV/Excel 名单批量生成奖状、结业证书、通知单
- 发送前检查文档中的个人信息与公文格式问题
- 无 Hancom Office 环境下生成可再编辑的 HWPX 报告

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L71: 이 패키지는 그 위에서 실무 자동화(양식 채우기·메일 머지·보고서 생성·미리보기·한컴 렌더)와 AI 에이전트 연동을 맡습니다.
> L77: |🔌|`python-hwpx-automation`|변환·양식 채움·메일 머지·미리보기·보고서 서식, `hwpx` CLI, MCP 서버, Claude Code·Codex 플러그인 (이 저장소)|
> L214: ## MCP 서버

## 星数曲线

```mermaid
xychart-beta
    title "airmang/python-hwpx-automation 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-12-03", "2026-12-12", "2026-12-22", "2026-12-23"]
    y-axis "stars" 68 --> 74
    line [69, 70, 71, 72, 73, 73]
```

2026-11-24 69 → 2026-12-23 73（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `bd580743b24a` · [字段定义](../../DATASET.md)*
