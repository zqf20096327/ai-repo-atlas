# cyzus/suzent

⭐ 75 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/cyzus/suzent) · [官网](https://suzent.com/) · 个人维护 · 中文 README

**本地优先的个人 AI agent：记忆、权限与运行时归用户所有**

桌面端个人 AI agent，将代理的身份、记忆、技能与运行时放在用户控制的设备上：记忆以 Markdown 文件存于本地磁盘并做夜间整理与混合检索；模型引擎可切换（内置 26 个提供方，含本地硬件路径）；操作经 Ask/Smart/Full Access 三种权限模式审查，可选 Docker 沙箱隔离执行；Regent 组件可在用户离开时代管项目并跟进会话。提供 Windows 安装包、macOS/Linux 安装脚本与 suzent CLI，支持无界面服务器部署。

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

- 记忆为本地 Markdown 文件，含证据提取、夜间整理与过期淡化机制
- 内置 26 个模型提供方，支持 OpenAI/Anthropic 兼容自定义端点与本地 Ollama/vLLM/SGLang
- Ask/Smart/Full Access 三种权限模式与 Docker 沙箱隔离
- Regent 代管项目工作，支持定时任务与检查点恢复

## 适用场景

- 在不依赖厂商云端的前提下维持个人 agent 的长期记忆
- 按会话切换模型而不丢失 agent 的记忆与技能
- 离线时由 agent 代为跟进多个项目并汇报待决策事项
- 在内网/本地硬件上运行 agent 并审查其文件操作

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: An open-source, local-first personal AI agent whose memory, authority, runtime, and continuity stay yours.
> L21: **SUZENT** [soo-zuh-nt] keeps an agent's identity, memory, skills, workspace, and runtime under your control. Use G
> L152: |**Smart**|Clearly low-risk actions run on their own. Everything else goes to a separate reviewer model, which app

## 星数曲线

```mermaid
xychart-beta
    title "cyzus/suzent 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-27", "2027-01-02"]
    y-axis "stars" 69 --> 76
    line [70, 71, 72, 73, 74, 75, 75]
```

2026-12-04 70 → 2027-01-02 75（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `ceccd3b4a907` · [字段定义](../../DATASET.md)*
