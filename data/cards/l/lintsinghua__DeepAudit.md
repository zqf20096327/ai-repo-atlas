# lintsinghua/DeepAudit

⭐ 7,451 · Python · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/lintsinghua/DeepAudit) · 组织维护 · 中文 README

**面向开发者的多智能体代码安全审计工具，自动挖掘漏洞并沙箱验证**

DeepAudit v4.0.0 是一个 AI 驱动的代码安全审计平台：导入 Git 仓库或 ZIP 归档后，用 Tree-sitter AST、SQLite FTS5、调用图等确定性代码索引替代 RAG，通过 Baseline→Architect→Parallel Hunt→Critic→Verifier→Report 六阶段对抗式多智能体流程产出漏洞发现，每条引用经 HardGate 对源码校验，Verifier 在 Docker 沙箱中做 PoC 回归验证。支持 Markdown/JSON/HTML/PDF 报告导出、增量断点续跑、GitHub/GitLab/Gitea 项目导入与双语界面。技术栈为 FastAPI + React/TypeScript，许可 AGPL-3.0。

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

- 六阶段对抗式多智能体审计引擎（Hunt/Critic/Verifier 独立复核）
- 确定性代码智能：Tree-sitter AST + SQLite FTS5 + 调用图，可选 Joern CPG/CodeQL
- Docker 沙箱离线 SAST（Semgrep/Bandit/Gitleaks 等）与 PoC 回归验证
- 浏览器内配置 20+ LLM 提供商与本地 Ollama，无需重启

## 适用场景

- 对自有代码仓库做安全审计并导出报告
- 对静态扫描器的告警做误报甄别与溯源验证
- 私有化部署本地模型做代码漏洞挖掘
- 跟踪多项目的整体安全态势

## 场景标签

`多智能体` `代码审查` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L32: - **Ground-Up Architecture Rebuild (Replacing RAG with Deterministic Code Intelligence):** Fully retires the legacy
> L167: **DeepAudit v4.0.0** connects static scanner signals to the exact files, symbols, and cross-file call paths that p
> L191: |1. **Baseline**|CodeIndex builds a Tree-sitter AST index, SQLite FTS5 search index, and call graph. The Docker sa

## 星数曲线

```mermaid
xychart-beta
    title "lintsinghua/DeepAudit 星数(近 25 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 7305 --> 7452
    line [7317, 7323, 7331, 7337, 7340, 7341, 7346, 7357, 7360, 7363, 7371, 7375, 7381, 7394, 7398, 7400, 7403, 7408, 7421, 7422, 7425, 7429, 7428, 7435, 7440]
```

2026-11-18 7,317 → 2026-12-17 7,440（+123）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `a7fe752676ac` · [字段定义](../../DATASET.md)*
