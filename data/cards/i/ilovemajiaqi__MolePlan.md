# ilovemajiaqi/MolePlan

⭐ 3 · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/ilovemajiaqi/MolePlan) · [官网](https://060709.xyz/moleplan) · 个人维护 · 中文 README

**大学生的校园学习助手：课表、笔记、待办、番茄钟与 AI 助手**

面向大学生的校园学习应用，提供三端形态：Flutter Android App、Vue3 Web 端与 Vue3 管理后台。功能覆盖课表导入、待办提醒、端侧优先的笔记、番茄钟专注统计、宿舍洗衣机位实时查询。AI 部分包括应用内多 Agent 人设助手（工具调用、SSE 流式回复）与官方 Agent Skill，让 ZCode/Claude Code 等 Agent 通过 13 个工具直接读写用户校园数据，水阀控制需手机确认。后端为 FastAPI + PostgreSQL，含注册码体系、Token 计量与审计日志，线上提供演示账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 助手支持真实工具调用与 SSE 流式回复，多 Agent 人设
- 官方 Agent Skill 提供 13 个工具，让外部 Agent 读写校园数据
- 笔记端侧存储优先，服务端仅同步摘要
- 管理后台含运营大屏、Token 用量与成本上限、只读角色体系

## 适用场景

- 管理课表、待办与作业提醒
- 用笔记记录学习内容并由 AI 总结
- 在对话中让 Agent 查日程、建待办、查洗衣机位
- 宿舍楼内查询洗衣机实时占用

## 场景标签

`AI 助手` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L5: **大学生的校园学习助手 —— 课表 · 笔记 · 待办 · 番茄钟 · AI 助手 · 洗衣机位**
> L40: |🤖|**AI 助手**|真实工具调用而非聊天套壳：查日程 / 答笔记 / 建待办 / 查洗衣机位 / 控制水阀，SSE 流式回复，多 Agent 人设（柚子 · 琪琪 · 绵绵 · AI 群聊）|
> L72: MolePlan 官方 Agent Skill（薄壳，v5.4.0，MIT）：让 **ZCode / Claude Code 等 Agent 直接读写你的校园数据**——不是聊天套壳，是真实工具调用。

## 星数曲线

```mermaid
xychart-beta
    title "ilovemajiaqi/MolePlan 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `35e1d20cf00a` · [字段定义](../../DATASET.md)*
