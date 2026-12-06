# airmang/python-hwpx-automation

⭐ 71 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/airmang/python-hwpx-automation) · [官网](https://pypi.org/project/hwpx-mcp-server/) · 个人维护 · 中文 README

**让 AI agent 通过 MCP 读取、编辑、校验本地 HWPX 文档的服务器**

基于 python-hwpx 引擎的应用包，提供 HWPX 文档转换、表单填充、邮件合并、预览与报告排版功能，并以 MCP 服务器和 Claude Code/Codex 插件形式供 agent 调用，附 hwpx CLI。无需安装 Hancom Office，可在 Windows/macOS/Linux 运行；保存路径经单一 SavePipeline 门禁做完整性/XML/OPC 检查，支持 workspace 路径白名单、自动 .bak 备份与 capability fail-closed。提供 minimal profile，为 27B 级小本地模型精简到 6 个工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器提供 HWPX 读取、检索替换、表单填充、文档生成、预览修复等工具
- minimal profile 为小本地模型精简至 6 个工具，长文本分片 stage_text 提交
- 保存前经 SavePipeline 门禁校验，自动备份 .bak，workspace 路径白名单限制
- 支持 markdown→报告生成、邮件合并、表格数值计算与公文规范检查

## 适用场景

- 让 Claude Code 等 agent 直接编辑本地 HWPX 公文并保留格式
- 批量进行表单填充与邮件合并生成报告
- 将 Markdown 原稿转换为 HWPX 报告文档
- 配置 Ollama/Open WebUI 的本地小模型调用精简工具集

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L28: |🔌|`python-hwpx-automation`|변환·양식 채움·메일 머지·미리보기·보고서 서식, `hwpx` CLI, MCP 서버, Claude Code·Codex 플러그인 (이 저장소)|
> L96: ## MCP 서버

## 星数曲线

```mermaid
xychart-beta
    title "airmang/python-hwpx-automation 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-28", "2026-12-03", "2026-12-06"]
    y-axis "stars" 67 --> 72
    line [68, 69, 70, 71, 71]
```

2026-11-06 68 → 2026-12-06 71（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `25a3be5d4ed4` · [字段定义](../../DATASET.md)*
