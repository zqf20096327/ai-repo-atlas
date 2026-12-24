# lintsinghua/DeepAudit

⭐ 7,484 · Python · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/lintsinghua/DeepAudit) · 组织维护 · 中文 README

**多智能体代码安全审计平台：自主协作挖洞并沙箱验证**

基于 FastAPI + React 的安全审计平台：导入 Git 仓库或 ZIP 后，用 Tree-sitter AST、SQLite FTS5、调用图与 LSP 建立确定性代码索引，按风险调度审计切片，经 6 阶段对抗式多智能体流程（Baseline→Architect→Parallel Hunt→Critic→Verifier→Report）生成带证据链的发现，Verifier 在 Docker 沙箱中做回归测试或静态证据链验证，支持 Markdown/JSON/HTML/PDF 导出。面向开发与安全人员，浏览器内可配置 20+ LLM 提供商、自定义中转与本地 Ollama。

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

- 6 阶段对抗式多智能体引擎，Critic 与 Verifier 独立复核证据
- Docker 沙箱离线 SAST（Semgrep/Bandit/Gitleaks 等）加可选 Joern/CodeQL
- HardGate 校验每条引用与实际源码一致，支持切片检查点续跑
- 浏览器内配置 20+ LLM 提供商与本地 Ollama，中英双语界面

## 适用场景

- 对 Git 仓库做全库安全审计并输出漏洞报告
- 粘贴代码片段做秒级即时安全检查
- 对小型代码库做逐文件定向扫描
- 用本地 Ollama 在私有环境运行审计流程

## 场景标签

`多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L32: - **Ground-Up Architecture Rebuild (Replacing RAG with Deterministic Code Intelligence):** Fully retires the legacy
> L167: **DeepAudit v4.0.0** connects static scanner signals to the exact files, symbols, and cross-file call paths that p
> L172: |**6-Phase Adversarial Multi-Agent Engine**|HardGate validates every citation against actual source; Critic and Ve

## 星数曲线

```mermaid
xychart-beta
    title "lintsinghua/DeepAudit 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 7333 --> 7497
    line [7346, 7357, 7360, 7363, 7371, 7375, 7381, 7394, 7398, 7400, 7403, 7408, 7421, 7422, 7425, 7429, 7428, 7435, 7440, 7451, 7457, 7463, 7466, 7475, 7481, 7484]
```

2026-11-25 7,346 → 2026-12-24 7,484（+138）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cef65489041f` · [字段定义](../../DATASET.md)*
