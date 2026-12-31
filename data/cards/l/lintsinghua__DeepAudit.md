# lintsinghua/DeepAudit

⭐ 7,507 · Python · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/lintsinghua/DeepAudit) · 组织维护 · 中文 README

**面向开发者/安全人员的多智能体代码漏洞审计工具，自动发现并验证漏洞**

基于 FastAPI + React 的代码安全审计平台，将静态扫描信号与确定性代码智能（Tree-sitter AST、SQLite FTS5、调用图、按需 LSP，可选 Joern/CodeQL）结合，运行 6 阶段对抗式多智能体流程（Baseline→Architect→Parallel Hunt→Critic→Verifier→Report），并通过 HardGate 校验每条引用证据；Verifier 在沙箱中运行回归测试或构建跨文件证据链，支持 Markdown/JSON/HTML/PDF 报告导出、检查点续跑、GitHub/GitLab/Gitea 导入与 ZIP 上传，可配置 20+ LLM 提供商与本地 Ollama。提供 OWASP Benchmark 评测数据。闭源版另有 CVE 发现记录。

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

- 6 阶段对抗式多智能体引擎（Hunt/Critic/Verifier 分离）与 HardGate 引用校验
- 两层确定性代码智能：Tree-sitter AST、SQLite FTS5、调用图、按需 LSP，可选 Joern/CodeQL
- 沙箱内运行 Semgrep/Bandit/Gitleaks 等 8 种离线 SAST 工具
- 支持 20+ LLM 提供商、自定义中转与本地 Ollama，界面中英双语

## 适用场景

- 对 Git 仓库或 ZIP 项目做全库安全审计并生成修复建议
- 替代人工复核 SAST 扫描器的告警、过滤误报
- 私有化部署下用 Ollama 对代码做漏洞检测
- 按 OWASP Top 10 规则集批量检查代码质量与安全

## 场景标签

`多智能体` `代码审查` `网络安全` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L32: - **Ground-Up Architecture Rebuild (Replacing RAG with Deterministic Code Intelligence):** Fully retires the legacy
> L167: **DeepAudit v4.0.0** connects static scanner signals to the exact files, symbols, and cross-file call paths that p
> L172: |**6-Phase Adversarial Multi-Agent Engine**|HardGate validates every citation against actual source; Critic and Ve

## 星数曲线

```mermaid
xychart-beta
    title "lintsinghua/DeepAudit 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 7362 --> 7520
    line [7375, 7381, 7394, 7398, 7400, 7403, 7408, 7421, 7422, 7425, 7429, 7428, 7435, 7440, 7451, 7457, 7463, 7466, 7475, 7481, 7484, 7486, 7490, 7492, 7494, 7502, 7507]
```

2026-12-02 7,375 → 2026-12-31 7,507（+132）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `43663ee5bb95` · [字段定义](../../DATASET.md)*
