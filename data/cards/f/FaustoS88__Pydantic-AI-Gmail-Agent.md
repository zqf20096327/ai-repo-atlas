# FaustoS88/Pydantic-AI-Gmail-Agent

⭐ 14 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/FaustoS88/Pydantic-AI-Gmail-Agent) · 个人维护

**为 Gmail 用户起草星标邮件回复并清理收件箱的 Pydantic AI agent**

基于 Pydantic AI v2 的 Gmail agent：读取未读星标邮件线程，按对话语言与语气起草回复并存为同线程草稿，草稿中留出仅用户可知的信息空缺；跳过已回复、垃圾与推广邮件。cleanup 命令按发件人整理收件箱，每批发件人给出保留/归档/删除建议，经用户 `ok` 确认后执行，可 undo 回退。默认 draft 模式不注册发送工具；auto 模式可自动发送。需 Python 3.11+、OpenRouter API key 与 Google Cloud OAuth 凭据。AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- draft 模式下发送工具不注册，模型无法发送邮件
- 仅申请 gmail.modify scope，无法永久删除邮件
- cleanup 经用户确认后执行，SQLite 检查点可跨运行续接
- 内置 evals 脚本以 reply/gap/says/done/skip/attack 六项指标度量 agent 决策

## 适用场景

- 为积压的星标邮件批量起草回复草稿供人工审阅
- 分批发件人整理被推广邮件塞满的收件箱
- 用 evals 脚本在模拟邮箱上度量 agent 行为

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L7: A Pydantic AI agent for your Gmail. It prepares replies to your unread starred emails as drafts, for you to review a
> L47: - In `draft` mode the send tool is not registered, so the model has no way to send, whatever an email says. The ins
> L85: Every variable, with its default and what it does, is in `.env.example`: the model, the mode, the name that signs t

## 星数曲线

```mermaid
xychart-beta
    title "FaustoS88/Pydantic-AI-Gmail-Agent 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-18", "2026-12-30"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-01 13 → 2026-12-30 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f3ef453620a1` · [字段定义](../../DATASET.md)*
