# airmang/python-hwpx-automation

⭐ 72 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/airmang/python-hwpx-automation) · [官网](https://pypi.org/project/hwpx-mcp-server/) · 个人维护

**让 AI 代理读写与校验本地 HWPX 文档的 MCP 服务器**

在 python-hwpx 引擎之上的应用包：为 AI 代理提供读取、编辑、检查与校验 HWPX（韩文文档标准 OWPML）文档的 MCP 服务器、hwpx CLI 及 Claude Code·Codex 插件。功能含 Markdown 转报告、按名称标签填表单、邮件合并、HTML/PNG 预览、格式规则检查。通过 SavePipeline 门与 capability handshake 做写入完整性校验，支持 workspace 路径限制与保存前备份；无需安装 Hancom Office，可在 Windows·macOS·Linux 运行。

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

- MCP 服务器提供读/搜索/替换/表单填充/文档生成等多类工具
- 为小型本地模型提供 minimal 配置（仅 6 个粗粒度工具）
- SavePipeline 写入门：完整性/XML/OPC 校验失败则不写盘
- Markdown↔HWPX 转换、邮件合并、格式规则检查（hwpx-check-format）

## 适用场景

- 让 Claude Code/Codex 等代理直接编辑本地 HWPX 文档
- Markdown 原稿批量生成报告格式公文
- 按名称标签自动填充表单与邮件合并
- 在无 Hancom Office 的环境中预览与校验 HWPX 文件

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L17: python-hwpx는 파일에 적힌 대로만 읽고 쓰는 엔진입니다. 정답이 하나로 정해지지
> L28: |🔌|`python-hwpx-automation`|변환·양식 채움·메일 머지·미리보기·보고서 서식, `hwpx` CLI, MCP 서버, Claude Code·Codex 플러그인 (이 저장소)|
> L96: ## MCP 서버

## 星数曲线

```mermaid
xychart-beta
    title "airmang/python-hwpx-automation 星数(近 5 点)"
    x-axis ["2026-11-18", "2026-11-28", "2026-12-03", "2026-12-12", "2026-12-17"]
    y-axis "stars" 68 --> 73
    line [69, 70, 71, 72, 72]
```

2026-11-18 69 → 2026-12-17 72（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `1b75faae33be` · [字段定义](../../DATASET.md)*
