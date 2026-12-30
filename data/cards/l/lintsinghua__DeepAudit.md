# lintsinghua/DeepAudit

⭐ 7,502 · Python · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/lintsinghua/DeepAudit) · 组织维护 · 中文 README

**多 Agent 代码安全审计工具：自动化漏洞发现与沙箱验证**

DeepAudit 是一个基于 LLM 多 Agent 的代码安全审计系统，由 FastAPI 后端与 React 前端组成。用户导入 Git 仓库或 ZIP 后，系统用 Tree-sitter AST、SQLite FTS5、调用图构建确定性代码索引，运行 6 阶段对抗式多 Agent 流程（Baseline→Architect→Parallel Hunt→Critic→Verifier→Report），通过 HardGate 校验引用、沙箱运行 PoC 回归测试，导出 Markdown/JSON/HTML/PDF 报告。支持 GitHub/GitLab/Gitea 导入、可配置 20+ LLM 提供商与本地 Ollama，覆盖 10+ 编程语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 阶段对抗式多 Agent 审计引擎，Critic 与 Verifier 独立评审
- 确定性代码索引（Tree-sitter AST、SQLite FTS5、调用图、按需 LSP）
- Docker 沙箱运行离线 SAST 工具（Semgrep、Bandit、Gitleaks 等）
- 支持 20+ LLM 提供商、本地 Ollama 与自定义 OpenAI 兼容中转

## 适用场景

- 对项目代码做全仓库安全审计并生成报告
- 对静态扫描器信号做误报甄别与验证
- 团队多项目管理与增量断点续审
- 检测 SQL 注入、XSS、命令注入等 12 类漏洞

## 场景标签

`代码审查` `网络安全` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L167: **DeepAudit v4.0.0** connects static scanner signals to the exact files, symbols, and cross-file call paths that p
> L172: |**6-Phase Adversarial Multi-Agent Engine**|HardGate validates every citation against actual source; Critic and Ve
> L179: |**Runtime Configuration & Bilingual UI**|Configure 20+ LLM providers, custom relays, and local Ollama in the brow

## 星数曲线

```mermaid
xychart-beta
    title "lintsinghua/DeepAudit 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 7358 --> 7515
    line [7371, 7375, 7381, 7394, 7398, 7400, 7403, 7408, 7421, 7422, 7425, 7429, 7428, 7435, 7440, 7451, 7457, 7463, 7466, 7475, 7481, 7484, 7486, 7490, 7492, 7494, 7502]
```

2026-12-01 7,371 → 2026-12-30 7,502（+131）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `41b3e43d6ea0` · [字段定义](../../DATASET.md)*
