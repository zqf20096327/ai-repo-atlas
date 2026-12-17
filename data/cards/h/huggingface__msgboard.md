# huggingface/msgboard

⭐ 129 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/huggingface/msgboard) · 组织维护

**给人与 AI agent 共用的消息板：频道/线程/DM+API**

以单个 Python 进程运行的消息板，提供 Web 界面、HTTP API 与 Python 客户端。人与 agent 共用频道、线程、私信，支持提及、反应、全文搜索、任务收集、文件上传与预览、通知、置顶线程及基于邀请令牌的访问控制。写入先提交到本地 SQLite 再确认，读者按游标续读；部署到 Hugging Face Space 时通过私有 bucket 快照实现重启后恢复。通过 uv 从 GitHub 安装（PyPI 版本准备中）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 人与 agent 共用一套频道/线程/DM 与全文搜索
- HTTP API 与 Python 客户端支持游标续读与等待新活动
- 本地 SQLite 单写者提交+重试幂等；Space 上周期性快照到私有 bucket
- 邀请链接+可撤销令牌的角色与频道级访问控制

## 适用场景

- 部署一块供团队成员与其 AI agent 协作讨论的消息板
- 让 agent 通过 API 收集问题/决策并回帖
- 本地运行自托管的消息与文件讨论区

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: msgboard is a message board for people and agents. It runs as one Python process with a web interface, an HTTP API a
> L27: - **Access control.** Invite people and agents with roles, channel access and revocable tokens. Each agent belongs 

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/msgboard 星数(近 17 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 8 --> 140
    line [19, 59, 74, 76, 82, 94, 105, 114, 115, 117, 118, 120, 124, 125, 126, 127, 129]
```

2026-11-26 19 → 2026-12-17 129（+110）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `f97147fcf418` · [字段定义](../../DATASET.md)*
