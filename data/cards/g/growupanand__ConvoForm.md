# growupanand/ConvoForm

⭐ 102 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/growupanand/ConvoForm) · [官网](https://convoform.com) · 个人维护

**对话式表单生成工具：一次一问，模糊回答自动追问**

ConvoForm 把静态表单转为对话式收集流程，每次只问一个问题，答案不符合要求时最多连续追问两次，保存后同时保留结构化答案与完整对话。创建者可用自然语言描述或从 Google Form/Sheet/Excel 生成表单草稿；支持 9 种答案类型（含照片、录像、重复分组）、英印双语、自定义主题与语气、批量生成个性化链接；答案可导出至 Google Sheets/Excel/CSV、通过签名 webhook 推送，表单还可在 Telegram 上运行。提供完成率与流失题目的分析面板，可用 Docker 自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 生成表单草稿，支持从 Google Form/Sheet/Excel 起步
- 答案不匹配时自动追问（最多连续两次），保留完整对话
- 9 种答案类型与英印双语支持
- Google Sheets/Excel/CSV 导出、签名 webhook、Telegram 渠道

## 适用场景

- 替代静态问卷，用对话方式收集更准确的结构化答案
- 从 CSV/Excel 批量生成带个性化参数的表单链接
- 自托管一套可对接 Google Sheets 与 webhook 的表单服务
- 查看表单完成率并定位流失最多的题目

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L16: ConvoForm turns a static form into a short conversation. It asks one question at a time and follows up when an answ
> L26: - **AI drafts the form**: Describe what you need, or start from a Google Form, a Google Sheet or an Excel file. The
> L27: - **Follow-up questions**: When an answer doesn't fit the question, the form asks again, up to two times in a row.

## 星数曲线

```mermaid
xychart-beta
    title "growupanand/ConvoForm 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 101 --> 103
    line [102, 102]
```

2026-11-30 102 → 2026-12-29 102（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `5e3db899c180` · [字段定义](../../DATASET.md)*
