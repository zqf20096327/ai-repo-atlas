# huggingface/agent-manager

⭐ 90 · JavaScript · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/huggingface/agent-manager) · 组织维护

**在私有云端集中管理多个 AI 编码 CLI 会话的工作台**

以 Hugging Face Docker Space 形式部署的 Web 工作台，用于从浏览器运行并管理 Claude Code、Codex、opencode 等多个编码 agent CLI：并排查看多任务、读取格式化对话或终端、浏览和编辑工作区文件、统一管理可复用 skills、查看 token 用量与费用，并支持定时提示与设备通知。依赖挂载在 /data 的私有存储桶跨重启保留文件与登录状态；应用本身无登录机制，需保持 Space 与存储桶为私有。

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

- 从浏览器并排运行与查看多个编码 agent CLI 会话
- 私有存储桶挂载 /data，跨重启保留文件、登录与对话历史
- Space 重启后可重启合格会话并恢复对话
- token 用量、费用估算与配额信息查看（因 provider 而异）

## 适用场景

- 在一处同时跟进多个编码 agent 任务
- 关闭浏览器后让 agent 继续运行并换设备接续
- 团队内集中管理可复用 agent skills 与会话共享

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: Run Claude Code, Codex, Antigravity CLI, opencode, pi, Hermes, OpenClaw and fx from
> L55: You need a Hugging Face account and access to at least one supported coding agent.

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/agent-manager 星数(近 15 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 70 --> 91
    line [71, 72, 73, 74, 75, 76, 77, 79, 81, 85, 86, 87, 88, 90, 90]
```

2026-11-12 71 → 2026-12-11 90（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `c9cb519e322c` · [字段定义](../../DATASET.md)*
