# ldbumble/taskuary

⭐ 159 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ldbumble/taskuary) · [官网](https://taskuary.com) · 组织维护 · 中文 README

**本地运行的 AI 任务工作台：邮件/聊天/工单整合成待审任务列表**

Taskuary 将邮件、聊天消息与工单合并为一个任务列表，AI agent 可调研请求、收集文件并起草回复，所有发送需用户审批（human-in-the-loop）。内置路由规则决定消息去向：加入既有任务、交由 agent 自动处理、留给人工或归入 FYI；未知发件人或疑似操纵 AI 的消息会暂停自动处理等待审查。支持 GitHub issues 与编码 agent 的自动启动配置，提供内置演示（无需账号或 AI key）。Windows 提供安装包，也可通过 pip 安装，agent 运行于 Windows/macOS，Linux 仅支持收件箱与报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 邮件/聊天/工单合并为任务列表，发送前需用户逐条审批
- 基于来源、发件人、对话与自定义规则的消息路由，可查看分派原因
- 可选择 Claude Code、Codex、Gemini、API 提供商或本地模型运行 agent
- 本地优先，内置含预置 agent 会话的虚构数据演示

## 适用场景

- 把供应商邮件自动整理成任务并起草回复待审
- 让编码 agent 复现 bug、修复并跑测试后再决定是否开 PR
- 在本地运行、不依赖云端账号地试用 AI 工作流

## 场景标签

`工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Taskuary turns email, chats and tickets into one task list.** AI agents can research a request, gather files and 
> L79: Choose **Claude Code, Codex, Gemini**, an API provider or a local model. Agents run on Windows and macOS. Linux sup

## 星数曲线

```mermaid
xychart-beta
    title "ldbumble/taskuary 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-06", "2026-12-19", "2026-12-23"]
    y-axis "stars" 151 --> 160
    line [152, 154, 155, 156, 157, 159, 159]
```

2026-11-24 152 → 2026-12-23 159（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e2eb0471e740` · [字段定义](../../DATASET.md)*
