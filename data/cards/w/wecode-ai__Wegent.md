# wecode-ai/Wegent

⭐ 919 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/wecode-ai/Wegent) · [官网](https://wecode-ai.github.io/wegent-docs) · 组织维护 · 中文 README

**可自托管的开源 AI 工作区：让 AI 执行编码与协作任务**

WeWork 桌面端提供一个自托管的 AI 工作区，用户在 My Tasks 中选择工作区、运行时和模型，AI 使用工具读取/编辑文件并运行命令，用户在同一会话中审查 diff 并要求修改。支持将对话分享为 issue 引入队友、个人助理与项目 agent，助理可跨成员委派任务、连接钉钉/邮件/GitHub 等外部应用，并支持远程访问、定时任务、监督模型与 CI 失败续跑。提供 macOS/Windows/Linux 安装包，本地任务无需 Wegent 登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 任务执行：选择工作区/运行时/模型，AI 读写文件并运行命令，diff 审查
- 个人助理与助理团队：任务拆分、跨成员委派、外部应用接入（钉钉/邮件/GitHub）
- 多任务并行（最多 4 个）与 Git worktree 隔离，支持 Codex/Claude Code/OpenCode/Antigravity 等运行时
- 远程访问手机跟进、定时任务、监督模型纠偏、CI 失败或用量限制后自动恢复

## 适用场景

- 让 AI 在本地项目中改代码、跑命令并审查变更
- 把对话分享为 issue 与队友和项目 agent 协作交付
- 配置个人助理自动处理指派 issue 与钉钉/邮件消息
- 在电脑上跑任务、用手机远程跟进进度

## 场景标签

`编码 Agent` `AI 助手` `聊天机器人` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Wegent is an open-source, self-hostable AI workspace.** In My Tasks on **WeWork** desktop, ask AI to edit files an
> L19: - **AI task execution (WeWork Harness)** — In **My Tasks**, choose a workspace, runtime and model. AI uses tools to
> L143: 1. Download WeWork (Wegent Desktop). Choose the full installer starting with `WeWork_` for macOS, Windows, or Linu

## 星数曲线

```mermaid
xychart-beta
    title "wecode-ai/Wegent 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 895 --> 920
    line [897, 898, 904, 905, 907, 908, 909, 910, 913, 914, 916, 918, 918]
```

2026-12-04 897 → 2027-01-02 918（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `1d94402eab87` · [字段定义](../../DATASET.md)*
