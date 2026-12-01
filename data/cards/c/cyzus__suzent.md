# cyzus/suzent

⭐ 70 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/cyzus/suzent) · [官网](https://suzent.com/) · 个人维护 · 中文 README

**本地优先的个人 AI agent：记忆、权限与模型选择归用户所有**

跨 Windows/macOS/Linux 的开源个人 AI agent，将身份、记忆、技能与运行时留在用户控制下。记忆以 Markdown 文件存储于本地磁盘，LanceDB 索引支持混合检索与过期淡出；动作经 Ask/Smart/Full Access 三种权限模式审查，可在 Docker 沙箱中隔离执行；内置 26 类模型供应商，可本地或云端切换而不丢失记忆。Regent 组件可在外出时代为跟进各项目会话。记忆与配置可迁移到新机器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记忆为本地 Markdown 文件，LanceDB 混合检索与夜间整理
- 三种权限模式加 Docker 沙箱隔离与活动时间线
- 内置 26 类供应商，可接入自有硬件上的 Ollama/vLLM/SGLang
- Regent 可将任务转交项目会话或 Codex/Claude Code

## 适用场景

- 个人助理长期记住偏好与项目细节，且可携带迁移
- 让 agent 在受控权限下自动执行文件与外部操作
- 无 API key 时在自有机器上以 Ollama 全本地运行

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: An open-source, local-first personal AI agent whose memory, authority, runtime, and continuity stay yours.
> L21: **SUZENT** [soo-zuh-nt] keeps an agent's identity, memory, skills, workspace, and runtime under your control. Use G
> L23: It is not a chat window. It remembers what you told it and what it learned, tidies that memory overnight, works thr

## 星数曲线

```mermaid
xychart-beta
    title "cyzus/suzent 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-20", "2026-12-01"]
    y-axis "stars" 66 --> 71
    line [67, 68, 67, 69, 70, 70]
```

2026-10-29 67 → 2026-12-01 70（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e80822a9c6bd` · [字段定义](../../DATASET.md)*
