# volcengine/volcengine-agent-toolkit

⭐ 44 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/volcengine/volcengine-agent-toolkit) · 组织维护 · 中文 README

**给 AI coding agent 安装火山引擎云资源管理 skill 的市场**

火山引擎团队维护的 skill marketplace，面向 Claude Code、Codex、Cursor、Gemini CLI、OpenCode 等 AI coding agent。默认只安装核心插件（账单、ve CLI、排障、文档检索、skill 发现、反馈），其他 skill 按火山引擎产品域（方舟、存储、数据库、容器等）拆分为可选插件，由 volcengine-find-skills 按 catalog 按需精确安装。内置远程 MCP 服务提供 API 检索调用与沙箱脚本，支持 tiny/read/confirm/full 四档调用策略，调用需注入调用方标识环境变量。安装脚本支持 GitHub 与 CDN 双下载源，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 核心插件默认安装，产品域 skill 由 finder 按 catalog 按需安装并校验
- 内置远程 MCP 服务，提供 API 调用、沙箱脚本与文档检索工具，带四档调用策略
- 安装脚本自动探测 GitHub，不通时走 CDN 并校验 SHA-256
- 支持 9 类宿主（Claude Code/Codex/Gemini CLI/Cursor/豆包工作模式等）

## 适用场景

- 让 AI coding agent 直接管理火山引擎的账单、存储、日志和数据库资源
- 在 Agent 对话中检索火山引擎官方文档与 API 规格并调用接口
- 把本地目录或 Git 仓库部署到火山引擎并排障

## 场景标签

 · 领域:云计算/Agent 工具链

## 证据(README 行号)

> L9: 火山引擎团队维护的 skill marketplace，面向 Claude Code / Codex / OpenCode / Cursor / Gemini CLI
> L10: 等 AI coding agent。仓库默认只安装核心插件；其他技能按火山引擎产品域拆分为可选插件，由
> L11: `volcengine-find-skills` 统一发现和安装。

## 星数曲线

```mermaid
xychart-beta
    title "volcengine/volcengine-agent-toolkit 星数(近 16 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03"]
    y-axis "stars" 21 --> 46
    line [24, 25, 23, 27, 28, 30, 31, 34, 36, 37, 38, 39, 40, 41, 42, 44]
```

2026-10-31 24 → 2026-12-03 44（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `63ed09e8c21c` · [字段定义](../../DATASET.md)*
