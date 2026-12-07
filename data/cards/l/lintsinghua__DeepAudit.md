# lintsinghua/DeepAudit

⭐ 7,403 · Python · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/lintsinghua/DeepAudit) · 组织维护 · 中文 README

**让非专业者也能运行的 AI 多智能体代码安全审计平台**

DeepAudit 是一个多智能体代码安全审计系统：导入 Git 仓库或 ZIP 后，先以 Tree-sitter AST、SQLite FTS5 与调用图构建确定性代码索引，再按 6 阶段对抗式流程（Baseline→Architect→Parallel Hunt→Critic→Verifier→Report）执行审计，HardGate 校验引用、Verifier 在 Docker 沙箱中做 PoC 验证，最终导出 Markdown/JSON/HTML/PDF 报告。提供 Web 界面（React+FastAPI）、双语 UI、项目管理与粘贴片段的即时分析，面向需要代码安全审计的开发者与团队。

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

- 6 阶段对抗式多智能体审计引擎，含 Critic/Verifier 独立复核
- Docker 沙箱运行离线 SAST 工具（Semgrep、Bandit 等）并支持沙箱 PoC 验证
- 支持 20+ LLM 提供商、自定义 OpenAI 兼容中转与本地 Ollama
- 报告导出 Markdown/JSON/HTML/PDF 四种格式，支持断点续跑

## 适用场景

- 一键部署后对自有项目做代码安全审计
- 对静态扫描器的告警做复核与误报消除
- 在私有环境通过 Ollama 运行本地模型做代码审计
- 生成含证据链与修复建议的安全审计报告

## 场景标签

`多智能体` `代码审查` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L32: - **Ground-Up Architecture Rebuild (Replacing RAG with Deterministic Code Intelligence):** Fully retires the legacy
> L167: **DeepAudit v4.0.0** connects static scanner signals to the exact files, symbols, and cross-file call paths that p
> L179: |**Runtime Configuration & Bilingual UI**|Configure 20+ LLM providers, custom relays, and local Ollama in the brow

## 星数曲线

```mermaid
xychart-beta
    title "lintsinghua/DeepAudit 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 7189 --> 7422
    line [7208, 7285, 7299, 7300, 7304, 7305, 7308, 7317, 7323, 7331, 7337, 7340, 7341, 7346, 7357, 7360, 7363, 7371, 7375, 7381, 7394, 7398, 7400, 7403]
```

2026-11-07 7,208 → 2026-12-07 7,403（+195）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `0d1477a75d58` · [字段定义](../../DATASET.md)*
