# secfoo-com/secfoo

⭐ 1,079 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/secfoo-com/secfoo) · [官网](https://secfoo.com) · 组织维护

**把已有编码 Agent 变成安全审查 CLI，输出 SARIF**

一个 AI 安全审查 CLI：调用用户机器上已有的编码 Agent（Claude Code、Codex、Gemini CLI、Copilot、Cursor 等）或直接用 API key，对目标仓库执行 SAST、密钥扫描、SCA、威胁建模与架构审查等 9 个技能。通过 MCP 将 Confluence、Jira、SharePoint、Notion 等文档源与本地 PDF/DOCX 作为审查上下文传入，报告含覆盖说明。发现可导出为 JSON Lines 或 SARIF 2.1.0 接入 GitHub code scanning，提供本地仪表板、GitHub Action、pre-commit、GitLab CI 集成，支持 --fail-on、--max-cost 与区分退出码。安装需 Python 3.10+ 或 npm，本地运行优先。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 个安全审查技能（SAST/密钥扫描/SCA/威胁建模/架构审查等）可并发运行
- 通过 MCP 接入 Confluence/Jira/SharePoint/Notion 等文档作为审查上下文，报告标注来源覆盖
- 发现导出 JSON Lines 或 SARIF 2.1.0，支持 GitHub Security 标签页与 PR 注释
- 自动探测 PATH 上的编码 Agent，或回退到 OPENAI/ANTHROPIC/GEMINI API key

## 适用场景

- 在 CI 中对仓库做自动化安全扫描并按严重度阻断合并
- 结合设计文档与工单做架构审查和威胁建模，比对文档与实现差距
- 对第三方供应商文档做风险评估与负责任 AI 合规检查
- 扫描本地或 GitLab/Bitbucket 私有仓库中的漏洞与泄露密钥

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: # secfoo — AI security review CLI
> L5:  Turn the coding agent you already have into a disciplined security reviewer.
> L6:  SAST, secret scanning, SCA, threat modeling and architecture review, with your design docs, Confluence and tickets 

## 星数曲线

```mermaid
xychart-beta
    title "secfoo-com/secfoo 星数(近 16 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 187 --> 1160
    line [268, 304, 312, 320, 323, 325, 388, 407, 418, 428, 648, 766, 1042, 1075, 1079, 1079]
```

2026-11-14 268 → 2026-12-01 1,079（+811）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `de9b79a2b12f` · [字段定义](../../DATASET.md)*
