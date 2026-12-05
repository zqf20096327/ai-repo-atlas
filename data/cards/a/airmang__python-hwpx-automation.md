# airmang/python-hwpx-automation

⭐ 71 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/airmang/python-hwpx-automation) · [官网](https://pypi.org/project/hwpx-mcp-server/) · 个人维护

**让 AI agent 读写检查本地 HWPX 文档的 MCP 服务器**

在 python-hwpx 引擎之上的自动化包，提供格式转换、表单填充、邮件合并、预览与报告模板功能，并内置 MCP 服务器与 Claude Code/Codex 插件，供 AI agent 读取、编辑、检查和验证本地 HWPX 文档。无需 Hancom Office，支持 Windows/macOS/Linux。安全机制包括保存管线完整性校验、workspace 路径限制与 capability handshake，另为小型本地模型提供 minimal 工具档。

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

- MCP 服务器暴露读取、检索替换、表单填充、文档生成等 HWPX 工具
- copy first · smallest edit · re-read 的安全编辑流程与保存完整性门控
- minimal profile 为小型本地模型精简为 6 个粗粒度工具
- 支持 Markdown 生成 HWPX、HTML/PNG 预览与格式规则检查

## 适用场景

- 在 Claude Desktop 或 VS Code 里让 AI 自动编辑韩文公文与报告
- 按名字标签批量填充表单与邮件合并
- 校验 HWPX 文档格式规则并导出 Markdown/PDF

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L19: MCP 서버와 Claude Code·Codex 플러그인도 여기 있습니다. 한컴오피스 없이 Windows·macOS·Linux에서 돌아갑니다.
> L83: ## MCP 서버
> L28: |🔌|`python-hwpx-automation`|변환·양식 채움·메일 머지·미리보기·보고서 서식, `hwpx` CLI, MCP 서버, Claude Code·Codex 플러그인 (이 저장소)|

## 星数曲线

```mermaid
xychart-beta
    title "airmang/python-hwpx-automation 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-28", "2026-12-03", "2026-12-05"]
    y-axis "stars" 67 --> 72
    line [68, 69, 70, 71, 71]
```

2026-11-02 68 → 2026-12-05 71（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `ea1ea63bcaed` · [字段定义](../../DATASET.md)*
