# airmang/python-hwpx-automation

⭐ 70 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/airmang/python-hwpx-automation) · [官网](https://pypi.org/project/hwpx-mcp-server/) · 个人维护

**让 AI agent 读写、编辑与校验本地 HWPX 文档的 MCP 服务器**

在 python-hwpx 引擎之上的应用包：提供 Markdown→HWPX 报告生成、表单按名称标签填充、邮件合并、HTML/PNG 预览、格式规则检查等能力，并附带 `hwpx` CLI、MCP 服务器与 Claude Code·Codex 插件。MCP 工具覆盖读取导航、搜索替换、表格表单填充、公文生成、渲染预览等；保存路径经 SavePipeline 完整性校验，支持 workspace 路径白名单与备份。运行于 Windows/macOS/Linux，无需安装 Hancom Office。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器提供读取、编辑、表单填充、校验等多类 HWPX 工具，含高级模式
- 为小上下文本地模型提供 minimal 档（仅 6 个粗粒度工具）
- SavePipeline 保存门校验完整性/XML/OPC，失败不写入；copy first · smallest edit 工作流
- 不依赖 Hancom Office 即可运行，可选 Hancom 渲染 PDF

## 适用场景

- 让 Claude Code / Codex 等 agent 自动编辑本地 HWPX 文档
- Markdown 原稿批量生成报告格式的韩文公文
- 按名称标签自动填充表单并做邮件合并
- 在无 Hancom Office 的环境读取、检查 HWPX 文件

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L28: |🔌|`python-hwpx-automation`|변환·양식 채움·메일 머지·미리보기·보고서 서식, `hwpx` CLI, MCP 서버, Claude Code·Codex 플러그인 (이 저장소)|
> L83: ## MCP 서버
> L140: 기본 모드에서 다수의 HWPX 도구를 제공하며, 고급 모드(`HWPX_AUTOMATION_ADVANCED=1`)에서 점검·검증용 도구가 추가됩니다.

## 星数曲线

```mermaid
xychart-beta
    title "airmang/python-hwpx-automation 星数(近 4 点)"
    x-axis ["2026-10-28", "2026-11-08", "2026-11-28", "2026-11-30"]
    y-axis "stars" 67 --> 71
    line [68, 69, 70, 70]
```

2026-10-28 68 → 2026-11-30 70（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b9585a490bbc` · [字段定义](../../DATASET.md)*
