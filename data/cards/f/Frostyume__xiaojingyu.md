# Frostyume/xiaojingyu

⭐ 37 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Frostyume/xiaojingyu) · [官网](https://frostyume.github.io/xiaojingyu/) · 个人维护 · 中文 README

**本地优先的个人 AI 助手：监听邮箱/日程/GitHub/论文并整理记忆**

面向 Windows 单机的本地优先个人助手，提供桌面工作台与 QQ 双端交互。通过本地只读增量监听 QQ 邮箱 IMAP、飞书 CalDAV 日程、GitHub 仓库与 arXiv/OpenAlex 论文，仅在变化时推送摘要；功能开关与状态查询由本地确定性规则执行，不调用大模型，语义摘要/反思任务才放行 LLM 调用。记忆与凭据存于本地 SQLite 与加密 .whale 归档，空闲时段归类对话生成认知周报。限制：仅支持 Windows 10/11，QQ 双端需额外登录 SnowLuma 网关。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 邮箱/日程/GitHub/论文四类信息源的只读增量监听与变更摘要
- 0-Token 确定性规则控制平面，桌面端与 QQ 私聊共享
- 长期记忆归类、认知成长周报与 SVG 记忆簇图谱
- 三重硬锁、域名白名单与写操作人工确认的安全边界

## 适用场景

- 持续追踪邮箱、GitHub 仓库和 arXiv 论文更新
- 整理日常对话沉淀为本地长期记忆并生成周报
- 在 QQ 上用自然语言开关助手功能而不消耗 Token

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L21: **小鲸鱼（XiaoJingYu）** 是一款本地优先（Local-First）的个人 AI 助手，提供 Windows 原生桌面端与 QQ/IM 双端交互。
> L23: 它面向持续性的日常与科研协作场景：通过本地监听追踪邮箱、日历、GitHub 仓库与学术论文，仅在内容变化时推送精简摘要；常用功能开关、参数调整与状态查询由本地规则直接执行，不消耗大模型 Token；系统会在空闲时段自动归类与提炼对
> L47: |放行大模型调用（`llmCallsAllowed`）|5|仅针对需要语义理解的反思/摘要任务放行，对应真实服务商 API `usage` 计费|

## 星数曲线

```mermaid
xychart-beta
    title "Frostyume/xiaojingyu 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-31"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-12-27 37 → 2026-12-31 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f903df53ce02` · [字段定义](../../DATASET.md)*
