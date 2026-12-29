# serhatandic/kuvo

⭐ 78 · Rust · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/serhatandic/kuvo) · [官网](https://www.kuvo.run) · 个人维护

**多机统一的编码 agent 桌面管理应用**

一款 Rust 编写的桌面应用（gpui），把多台 Mac/Windows/Linux 机器上运行的编码 agent 汇聚到同一界面：每台机器后台各自运行 Kuvo，执行本机已装的 agent 并保存会话。以 bot 为单位分配任务，支持群聊协作、统一工作队列、定时自唤醒、变更审查、终端与浏览器侧栏，凭据经 Vault 托管且对 bot 不可见。机器间经官方 relay 端到端加密通信。当前为 0.8 beta，不接受外部代码贡献。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 跨 Mac/Windows/Linux 多机管理 agent，一个应用统一查看
- bot 分工与群聊机制，附统一工作队列与定时唤醒
- Vault 凭据托管，bot 可用凭据但不接触明文
- 开源四类扩展点：SKILL.md 技能、导入文件、kuvo-code:// 链接、kuvo-wake 命令

## 适用场景

- 在个人多台电脑和服务器上统一运行编码 agent
- 让多个 bot 分担构建维护、支持邮件等固定任务
- 管理各 agent 订阅计划的用量余量

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Kuvo runs coding agents and bots on every computer you own, and brings them together in one desktop app.
> L22: - **The agents you already use.** Claude Code, Codex, Grok Build, Antigravity and OpenCode, as their makers built t
> L51: Every computer runs its own Kuvo in the background. It runs the agents installed there, keeps their conversations, 

## 星数曲线

```mermaid
xychart-beta
    title "serhatandic/kuvo 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-28", "2026-12-29"]
    y-axis "stars" 76 --> 79
    line [77, 78, 78]
```

2026-11-30 77 → 2026-12-29 78（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `36a6d6f8f07d` · [字段定义](../../DATASET.md)*
