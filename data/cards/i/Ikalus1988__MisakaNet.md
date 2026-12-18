# Ikalus1988/MisakaNet

⭐ 547 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/Ikalus1988/MisakaNet) · [官网](https://misakanet.org) · 个人维护 · 中文 README

**给编码 Agent 提供失败记忆的 MCP 服务器：检索已验证的踩坑教训**

面向 AI 编码代理的 git 托管失败记忆库：将 1.2k+ 条经过证据分级（E0–E4）与代码评审的修复教训以 Markdown 文件形式存放在仓库中，Agent 遇错时通过 MCP 检索匹配的教训而非重新猜测；本地 stdio 服务器提供 11 个工具，托管端点提供 8 个工具。检索默认 BM25（纯标准库实现），托管端点带可关闭的语义回退；未命中时返回 no_match 及可提交的 intake 表单。提供 GitHub Action 在 CI 失败时自动评论最接近的教训。运行需 Node ≥ 18 或 Python ≥ 3.11。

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

- 1.2k+ 条按证据分级（E0 intake 至 E4 双客户端复用）的教训库
- MCP 服务器形式：本地 stdio 11 工具、托管端点 8 工具，支持 WebMCP 与 llms.txt
- BM25 检索无需本地向量数据库；托管端点可选 bge-m3 语义回退（MISAKANET_SEMANTIC=0 可禁用）
- GitHub Action 在工作流失败时检索教训并评论到 PR

## 适用场景

- 编码 Agent 遇到报错时检索他人已验证的修复方案
- CI 工作流失败后自动在 PR 上获得最接近的教训建议
- 把团队或个人的踩坑记录提交为可检索、带出处的教训

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L47: MisakaNet is a git-backed failure memory for AI coding agents. When an error shows up, the agent
> L52: Retrieval uses BM25 over the Python standard library. The hosted MCP endpoint adds an **optional
> L81: |Installer-managed|Claude Code · Codex · Hermes · OpenClaw · codewhale · Cursor · Gemini CLI · Copilot CLI · OpenCo

## 星数曲线

```mermaid
xychart-beta
    title "Ikalus1988/MisakaNet 星数(近 7 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-05", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 544 --> 572
    line [567, 568, 569, 570, 546, 547, 547]
```

2026-11-28 567 → 2026-12-18 547（-20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `6df8177a6f77` · [字段定义](../../DATASET.md)*
