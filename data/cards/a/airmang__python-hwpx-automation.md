# airmang/python-hwpx-automation

⭐ 72 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/airmang/python-hwpx-automation) · [官网](https://pypi.org/project/hwpx-mcp-server/) · 个人维护

**让 AI 代理读写、编辑、校验本地 HWPX 文档的 MCP 服务器**

基于 python-hwpx 引擎的 HWPX 文档自动化包，通过 MCP 服务器向 AI 代理提供文档读取、检索替换、表格与表单填写、mail merge、报告生成、预览渲染与校验等工具，并提供 hwpx CLI 与 Python API。无需安装韩Office 即可在 Windows/macOS/Linux 运行；修改在副本上进行，保存路径经过 SavePipeline 完整性/OPC/开档安全检查，支持 Ollama 等小型本地模型的 minimal 工具档位。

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

- MCP 工具覆盖读取、检索替换、表单填写事务、文档生成与校验（高级模式含检查工具）
- 原样填写 .hwpx 表单并事后验证只改动了允许范围（analyze→apply→verify）
- Markdown/JSON 规格（document_plan.v1）编译为含甘特图、预算表的 HWPX
- minimal 档位将工具缩减为六项以适配小上下文本地模型

## 适用场景

- 不动版式地批量填写机构发来的申请表、计划书表单
- 把会议纪要 Markdown 转成公文体报告的 HWPX 文档
- 按名单 Excel 逐行批量生成奖状、结业证书
- 发送前检查文档中的个人隐私信息与公文格式问题

## 场景标签

`文档解析` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L203: ```bash
> L208: MCP 클라이언트 설정 파일에 아래 블록 하나면 `hwpx` 서버를 잡습니다. Claude Desktop은 `claude_desktop_config.json`,
> L263: 기본 모드에서 다수의 HWPX 도구를 제공하며, 고급 모드(`HWPX_AUTOMATION_ADVANCED=1`)에서 점검·검증용 도구가 추가됩니다.

## 星数曲线

```mermaid
xychart-beta
    title "airmang/python-hwpx-automation 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-28", "2026-12-03", "2026-12-12", "2026-12-21"]
    y-axis "stars" 68 --> 73
    line [69, 70, 71, 72, 72]
```

2026-11-22 69 → 2026-12-21 72（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `69715f73cd39` · [字段定义](../../DATASET.md)*
