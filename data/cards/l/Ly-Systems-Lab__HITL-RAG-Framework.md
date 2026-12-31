# Ly-Systems-Lab/HITL-RAG-Framework

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Ly-Systems-Lab/HITL-RAG-Framework) · 个人维护 · 中文 README

**人机协同 RAG 框架：检索过程留痕、答错可归因到阶段**

RAGBox 是一个 Python 框架，将检索分为 L0/L1/L2a/L2b 四层漏斗，每层留 trace，答错时可归因到检索失败、挑选失败或语料覆盖缺口；模型只做转述查询、挑块、打标，展示正文为语料原文逐字。提供 CLI、绑定 127.0.0.1 的本地 Web UI、零 API key 的确定性哈希演示路径，以及给外部 Agent 调用的只读外置记忆协议（locate/chunk）。无 pip 安装包，需从仓库根运行；不支持远程访问、多用户与断点续跑。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐级检索漏斗与 trace 留痕，答错归因到检索/挑选/覆盖三阶段
- 零 API key 演示路径：demo:hash 确定性哈希嵌入，不联网
- 只读外置记忆协议：Agent 经 CLI 调 locate/chunk，返回指针与受限摘录
- v1.2 操作员契约：动作白名单、偏离默认需 --simulate 并写 --why

## 适用场景

- 排查 RAG 系统答错的原因在检索还是模型
- 为 AI Agent 挂载可回溯原文的只读外置记忆
- 本地离线环境用 Ollama 跑检索而不外发数据

## 场景标签

`RAG` `LLM 可观测性` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L47: RAGBox 可以完全独立使用；反过来，任何能执行 CLI 的 Agent 也可以把它当**只读外置记忆**：
> L105: > **模型只是过滤器，不是作者。** 它只做三件事：把问题转述成贴近语料的查询、
> L28: 不是又一个「能问答的知识库」，而是让**检索过程可见**的框架：每次答错，都能回答「错在哪一步」。

## 星数曲线

```mermaid
xychart-beta
    title "Ly-Systems-Lab/HITL-RAG-Framework 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `533171262154` · [字段定义](../../DATASET.md)*
