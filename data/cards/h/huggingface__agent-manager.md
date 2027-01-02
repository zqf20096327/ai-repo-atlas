# huggingface/agent-manager

⭐ 104 · JavaScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/huggingface/agent-manager) · 组织维护

**浏览器里集中管理多个 AI 编码 CLI 会话的私有工作台**

以 Docker Space 形式部署的私有云端管理面板：在浏览器中同时运行 Claude Code、Codex、opencode 等多种编码 agent CLI，按项目分组会话、并排查看对话、打开终端、浏览/编辑工作区文件、管理可复用 skills，并提供 token 用量与费用估算、定时提示与重启后续接对话等机制。依赖 Hugging Face 账号、私有存储桶挂载 /data 持久化，本产品自身无登录系统，需保持 Space 与桶为私有。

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

- 一个浏览器界面并排管理多个编码 agent CLI 会话
- 会话按项目分组、Overview 视图标记需关注的回复
- 挂载 /data 私有桶，重启后可恢复文件与会话状态
- token 用量/费用估算、定时提示与远程 agent 接入

## 适用场景

- 同时跟进多个编码 agent 任务并排查看进度
- 换设备后接续仍在 Space 后端运行中的会话
- 统一管理多个 agent 共用的 skills 与登录凭据

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: Run Claude Code, Codex, Antigravity CLI, opencode, pi, Hermes, OpenClaw and fx from
> L55: You need a Hugging Face account and access to at least one supported coding agent.

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/agent-manager 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 79 --> 106
    line [81, 85, 86, 87, 88, 90, 91, 92, 94, 95, 96, 98, 99, 100, 99, 100, 102, 104, 104]
```

2026-12-03 81 → 2027-01-02 104（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `fca2f5d788f8` · [字段定义](../../DATASET.md)*
