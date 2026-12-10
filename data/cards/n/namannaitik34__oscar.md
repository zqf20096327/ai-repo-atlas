# namannaitik34/oscar

⭐ 3 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/namannaitik34/oscar) · 个人维护

**替你参会并生成会议纪要的 AI 助手**

Oscar 是一个以机器人身份加入 Google Meet、Zoom 和 Teams 会议的 AI 助手：会前接收议程、要点、笔记与授权规则；会中通过 Recall.ai 获取实时转写，基于笔记在会议聊天中回答问题，并按规则在 Discord 上向你请求批准；会后生成纪要、行动项、个人简报、完整转写与跟进邮件草稿。决策链为触发过滤→LLM 结构化判定→代码级安全守卫，超出规则的承诺会升级给用户。本地 Python 运行，部署文档支持 VPS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 Oscar (<名字>'s AI assistant) 身份加入 Google Meet/Zoom/Teams 会议
- 代码级安全守卫（apply_guard），未授权承诺会升级为 Discord 审批
- 会后输出纪要、行动项、个人简报、完整转写与跟进邮件草稿
- 集成 Google Calendar 导入会议与 Gmail 只读搜索

## 适用场景

- 让助手替自己出席例行会议并汇报要点
- 会议中基于个人笔记由 AI 代答聊天提问
- 自动生成可分享的会议纪要与跟进邮件
- 对超出授权范围的请求进行人工审批

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6: Oscar is an AI assistant that attends meetings for you, openly as **"Oscar (&lt;your name&gt;'s AI assistant)"**.
> L17: utterance ─► trigger filter ─► LLM (structured Decision) ─► safety guard ─► ignore | reply in chat | escalate to yo

## 星数曲线

```mermaid
xychart-beta
    title "namannaitik34/oscar 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c75224ca3d82` · [字段定义](../../DATASET.md)*
