# tuan-hg/daecore

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/tuan-hg/daecore) · [官网](https://pypi.org/project/daecore/) · 个人维护

**给 AI agent 提供跨会话/工具/模型的本地共享记忆**

以本地 MCP 服务器形式运行的 agent 记忆基础设施：agent 通过 recall/browse/remember/correct_memory 等工具保存、检索、更正决策与见解，并可将项目文档（Markdown/PDF/docx 等）建入索引一并检索。两个微调搜索模型经 ONNX Runtime 本地运行，记忆与索引静态加密，搜索无需 LLM API key。安装脚本覆盖 Windows/macOS/Linux，setup 可接入 8 种 agent，支持 Claude Code 与 Codex 记忆文件同步。Intel Mac 与 ARM/musl Linux 暂无法完成 setup，模型以英文为主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 MCP 服务器提供记忆全生命周期工具（保存/检索/更正/撤销）
- 两个微调模型（EmbeddingGemma 300M + Ettin 150M）本地运行，搜索无需 LLM API key
- 引用文档变更时标记受影响的记忆，并保留更正历史
- 一条 setup 命令接入 8 种 agent，支持 Claude Code/Codex 记忆同步

## 适用场景

- 让不同 AI 编码工具共享项目决策记录，避免重复踩坑
- 检索某条决策背后的文档依据及其变更状态
- 在本地离线环境保存和检索 agent 工作记忆

## 场景标签

`Agent 记忆` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Local, encrypted memory that Claude&nbsp;Code, Codex and other supported agents share via&nbsp;MCP.
> L54: Two fine-tuned search models run locally on your machine. Your memory and
> L218: Setup manages the MCP connection

## 星数曲线

```mermaid
xychart-beta
    title "tuan-hg/daecore 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `a0c6270b8ee5` · [字段定义](../../DATASET.md)*
