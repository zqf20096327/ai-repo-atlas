# ldbumble/taskuary

⭐ 159 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ldbumble/taskuary) · [官网](https://taskuary.com) · 组织维护 · 中文 README

**把邮件、聊天、工单合并成任务清单的本地 AI 工作助手**

本地运行的桌面应用：将邮件、聊天与工单汇入统一任务列表，AI 代理可调研请求、收集文件并起草回复，所有外发内容须经用户审批。内置路由机制按来源、发件人与规则决定消息进入任务、FYI 或等待人工处理；支持定时回访与任务重开。代理可选用 Claude Code、Codex、Gemini、API 提供商或本地模型，Windows/macOS 运行代理，Linux 仅支持收件箱与报告。v0.5.0.39 属早期版本，1.0 前可能存在破坏性变更。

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

- 邮件/聊天/工单统一为有序任务清单，外发前逐条审批
- 按来源、发件人、对话与规则自动分派代理或人工
- 代理支持定时回访与延续既有任务上下文
- 可选 Claude Code、Codex、Gemini、API 提供商或本地模型

## 适用场景

- 让代理先调研供应商邮件并起草议价回复，我再决定发送
- 把 GitHub issue 交给代理复现、修复并跑测试，最后由我决定是否开 PR
- 对账任务中让代理比对银行流水与导出文件并解释差异

## 场景标签

`工作流自动化` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L10: **Taskuary turns email, chats and tickets into one task list.** AI agents can research a request, gather files and 
> L79: Choose **Claude Code, Codex, Gemini**, an API provider or a local model. Agents run on Windows and macOS. Linux sup

## 星数曲线

```mermaid
xychart-beta
    title "ldbumble/taskuary 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-27", "2026-12-04", "2026-12-06", "2026-12-19", "2026-12-21"]
    y-axis "stars" 151 --> 160
    line [152, 154, 155, 156, 157, 159, 159]
```

2026-11-22 152 → 2026-12-21 159（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `5dd31bc91883` · [字段定义](../../DATASET.md)*
