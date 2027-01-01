# airmang/python-hwpx-automation

⭐ 73 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/airmang/python-hwpx-automation) · [官网](https://pypi.org/project/hwpx-mcp-server/) · 个人维护

**让 AI 代理读写校验本地 HWPX 文档的 MCP 服务器与 Python 工具包**

面向韩文 HWPX 文档的自动化包，在 python-hwpx 引擎之上提供三类能力：按名字标签填表并保留原版式、从 Markdown/JSON 规格（document_plan.v1）编译生成含甘特图与预算表的 HWPX、以及邮件合并批量出证。通过 MCP 服务器接入 Claude Code、Codex、claude.ai、ChatGPT 等代理，代理只在副本上操作并经安全门校验。另带 hwpx CLI 做页面适配、数字核对、用语/打印/个人信息检查。不需要安装韩办公软件即可在 Windows/macOS/Linux 运行。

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

- MCP 服务器形式接入 Claude Desktop、VS Code、Gemini CLI、Cursor 等客户端
- 表格/图形由输入数据计算生成，支持 layout/palette/font_pack 设计选项
- 本地小模型路径 LocalTask 可用 Ollama 或 OpenAI 兼容服务器抽取表单值
- 命令行检查工具覆盖页面适配、数字核对、用语、打印与个人信息

## 适用场景

- 机构下发的 HWPX 申请表只填空格不动版式
- 把会议纪要 Markdown 转成公文格式的报告文档
- 按 Excel 名单批量生成奖状或结业证书
- 发送前检查文档中的个人信息与公文用语

## 场景标签

 · 领域:办公/文档自动化

## 证据(README 行号)

> L70: python-hwpx가 HWPX 공개 표준(OWPML, KS X 6101)에 맞춰 문서를 읽고 쓰는 엔진이라면,
> L71: 이 패키지는 그 위에서 실무 자동화(양식 채우기·메일 머지·보고서 생성·미리보기·한컴 렌더)와 AI 에이전트 연동을 맡습니다.
> L88: |파이썬 코드|`pip install -U python-hwpx-automation` (python-hwpx 7.0도 함께 설치됩니다)|

## 星数曲线

```mermaid
xychart-beta
    title "airmang/python-hwpx-automation 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-12", "2026-12-22", "2027-01-01"]
    y-axis "stars" 69 --> 74
    line [70, 71, 72, 73, 73]
```

2026-12-02 70 → 2027-01-01 73（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `484ccaed4085` · [字段定义](../../DATASET.md)*
