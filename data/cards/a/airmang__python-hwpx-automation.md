# airmang/python-hwpx-automation

⭐ 73 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/airmang/python-hwpx-automation) · [官网](https://pypi.org/project/hwpx-mcp-server/) · 个人维护

**让 AI 代理读写校验本地 HWPX 文档的 MCP 服务器**

在 python-hwpx 引擎之上提供韩文 HWPX/HWP 文档的实务自动化层：保留原格式按名称标签填充表单、Markdown/JSON 规格生成报告、CSV/Excel 邮件合并、页数与数字核对、个人信息扫描等，附 hwpx CLI。通过 MCP 服务器接入 Claude Code、Codex 等代理客户端，编辑均在副本上进行并经安全门校验。依赖 Python 3.10+ 与 python-hwpx 7.0+，无需安装 Hancom Office。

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

- MCP 服务器支持 Claude Desktop/VS Code/Gemini CLI 等客户端配置
- 表单填充保留原文档结构并用 analyze/apply/verify 三步验证
- LocalTask/LocalChat API 支持经 Ollama 或 OpenAI 兼容服务器的本地小模型抽取字段
- 提供 hwpx CLI 及页面适配、数字核验、文风检查等校验命令

## 适用场景

- 机构下发表单不改动版式仅填值并校验
- 会议纪要 Markdown 自动转公函报告
- 名单批量生成证书类文档
- AI 代理在副本上安全编辑 HWPX 文档

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L70: python-hwpx가 HWPX 공개 표준(OWPML, KS X 6101)에 맞춰 문서를 읽고 쓰는 엔진이라면,
> L71: 이 패키지는 그 위에서 실무 자동화(양식 채우기·메일 머지·보고서 생성·미리보기·한컴 렌더)와 AI 에이전트 연동을 맡습니다.
> L77: |🔌|`python-hwpx-automation`|변환·양식 채움·메일 머지·미리보기·보고서 서식, `hwpx` CLI, MCP 서버, Claude Code·Codex 플러그인 (이 저장소)|

## 星数曲线

```mermaid
xychart-beta
    title "airmang/python-hwpx-automation 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-12", "2026-12-22", "2026-12-27"]
    y-axis "stars" 69 --> 74
    line [70, 71, 72, 73, 73]
```

2026-11-28 70 → 2026-12-27 73（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `613d04634689` · [字段定义](../../DATASET.md)*
