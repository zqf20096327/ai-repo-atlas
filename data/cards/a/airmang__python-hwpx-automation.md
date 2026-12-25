# airmang/python-hwpx-automation

⭐ 73 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/airmang/python-hwpx-automation) · [官网](https://pypi.org/project/hwpx-mcp-server/) · 个人维护

**无需 Hancom Office 的 HWPX 文档自动化库与 MCP 服务器**

在 python-hwpx 引擎之上提供 HWPX（韩国 OWPML 标准）文档的实务自动化：按名称标签填表并保留原格式、从 Markdown/JSON 规格生成含甘特图与预算表的文档、邮件合并批量生成证书、页面适配/数字校验/打印检查等核验命令。同时提供 hwpx CLI、MCP 服务器与 Claude Code/Codex 插件，使 AI 代理能在副本上通过验证过的工具操作本地文档；支持 Ollama 等本地小模型抽取表单值并经人工审核后保存。依赖 Python 3.10+ 与 python-hwpx 7.0+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 名称标签定位填表，保留原格式并事后验证改动范围
- Markdown 与 document_plan.v1 JSON 规格编译为 HWPX
- MCP 服务器与 Claude Code/Codex 插件，代理仅通过验证工具操作文档副本
- LocalTask API 配合 Ollama 本地模型抽取表单值，保存前需人工审核

## 适用场景

- 机关/学校下发的申请表、计划书保持原版式只填值
- 把会议纪要 Markdown 转成公文体 HWPX 报告
- 按 Excel 名单批量生成奖状、结业证书
- 让 Claude 等 AI 代理读取、修改、检查本地 HWPX 文件

## 场景标签

`文档解析` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L70: python-hwpx가 HWPX 공개 표준(OWPML, KS X 6101)에 맞춰 문서를 읽고 쓰는 엔진이라면,
> L77: |🔌|`python-hwpx-automation`|변환·양식 채움·메일 머지·미리보기·보고서 서식, `hwpx` CLI, MCP 서버, Claude Code·Codex 플러그인 (이 저장소)|

## 星数曲线

```mermaid
xychart-beta
    title "airmang/python-hwpx-automation 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-03", "2026-12-12", "2026-12-22", "2026-12-25"]
    y-axis "stars" 68 --> 74
    line [69, 70, 71, 72, 73, 73]
```

2026-11-26 69 → 2026-12-25 73（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `403a97e76545` · [字段定义](../../DATASET.md)*
