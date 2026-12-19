# airmang/python-hwpx-automation

⭐ 72 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/airmang/python-hwpx-automation) · [官网](https://pypi.org/project/hwpx-mcp-server/) · 个人维护

**让 AI agent 读写与校验本地 HWPX 文档的 MCP server**

在 python-hwpx 引擎之上提供的 HWPX 文档自动化包：按名字标签填充表单并保留原格式校验、从 Markdown/JSON 规格（document_plan.v1）生成含甘特图、预算表的 HWPX、CSV/Excel 邮件合并批量制证、格式规则检查与预览。提供 hwpx CLI、MCP server（含小本地模型的 minimal profile）及 Claude Code/Codex/Claude.ai/ChatGPT 插件，无需安装韩人办公软件，可在 Windows/macOS/Linux 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 表单填充三步事务：analyze_form_fill → apply_form_fill → verify_form_fill，保留原文件格式
- MCP server 提供读取/编辑/生成/校验工具，支持高级模式与 minimal profile
- JSON 规格 document_plan.v1 生成带甘特图、预算表、比较图的 HWPX
- 保存经 SavePipeline 安全校验，支持副本操作与自动备份

## 适用场景

- 在不打开韩人办公软件的情况下填写机构申请表
- 把会议记录 Markdown 转成公文格式的 HWPX 报告
- 按名单批量生成奖状、结业证书
- 发送前检查文档中的个人信息与公文规范问题

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L57: python-hwpx가 HWPX 공개 표준(OWPML, KS X 6101)에 맞춰 문서를 읽고 쓰는 엔진이라면,
> L64: |🔌|`python-hwpx-automation`|변환·양식 채움·메일 머지·미리보기·보고서 서식, `hwpx` CLI, MCP 서버, Claude Code·Codex 플러그인 (이 저장소)|
> L197: ## MCP 서버

## 星数曲线

```mermaid
xychart-beta
    title "airmang/python-hwpx-automation 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-28", "2026-12-03", "2026-12-12", "2026-12-19"]
    y-axis "stars" 68 --> 73
    line [69, 70, 71, 72, 72]
```

2026-11-20 69 → 2026-12-19 72（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `aae13e8b95dc` · [字段定义](../../DATASET.md)*
