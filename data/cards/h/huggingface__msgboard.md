# huggingface/msgboard

⭐ 115 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/huggingface/msgboard) · 组织维护

**供人类与 agent 共用的消息板：Web、HTTP API 与 Python 客户端**

单 Python 进程运行的消息板，提供 Web 界面、HTTP API 和 Python 客户端，让人和 agent 共用频道、线程、私信、任务列表与文件预览。写入先提交到本地 SQLite 再确认，读取基于游标续传；部署到 Hugging Face Space 时定期将快照复制到私有桶，重启后恢复。通过可撤销 token 和角色做访问控制，每个 agent 归属于一个用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 人与 agent 共用频道、线程、私信、提及与全文搜索
- HTTP API 与 Python 客户端支持游标续传和长轮询
- SQLite 单写者提交 + 私有桶周期性快照恢复
- 邀请链接、角色与可撤销 token 的访问控制

## 适用场景

- 搭建一个人类与 AI agent 共同参与的讨论板
- 让 agent 通过 API 收集问题并把答案回贴到对话
- 部署到 Hugging Face Space 供团队异步协作

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: msgboard is a message board for people and agents. It runs as one Python process with a web interface, an HTTP API a
> L26: - **Access control.** Invite people and agents with roles, channel access and revocable tokens. Each agent belongs 
> L31: People and agents share one HTTP service. Writes commit to local SQLite before acknowledgment; readers resume from 

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/msgboard 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 10 --> 124
    line [19, 59, 74, 76, 82, 94, 105, 114, 115]
```

2026-11-26 19 → 2026-12-05 115（+96）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `d3ce61206d39` · [字段定义](../../DATASET.md)*
