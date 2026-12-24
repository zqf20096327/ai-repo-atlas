# hilmifuadi/ai-skills

⭐ 6 · MIT · 推送 2026-12-12 · [GitHub](https://github.com/hilmifuadi/ai-skills) · 个人维护

**面向消费者的二手 PC/手机比价选购 agent 技能包**

由两个 agent 技能组成：compare-pc（台式机/笔记本）与 compare-hp（手机）。用户把市场截图或链接发给支持 skills 的 AI，技能按固定评分规则输出 0–100 分类得分、本地货币性价比、月电费、手机入网注册核查（如印尼 IMEI、巴基斯坦 PTA）与线下验货清单。内置六个国家的二手市场画像，其他国家回退通用配置。需用户自备 Claude/ChatGPT/Gemini 等会话入口，评分基于公开数据而非实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个技能：compare-pc 与 compare-hp，按需求调整评分权重
- 六国二手市场画像（印尼、印度、巴西、巴基斯坦、尼日利亚、菲律宾）
- 手机入网注册核查覆盖 IMEI/CEIR/PTA/Anatel/NCC
- 提供 Claude Code 安装路径与 Claude.ai 上传方式

## 适用场景

- 对比几条二手手机/电脑 listing，判断哪个更值
- 买自定义装机配置前核各零件报价与电费
- 买进口手机前查注册/入网风险
- 卖家发布前核对自己定价是否合理

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L9: So I made a skill for that. You send your AI the listings (screenshots or links), and it does the research for you: 
> L11: It works with any AI that supports skills or can read a link: Claude, ChatGPT, Gemini, and others.
> L22: Two skills:

## 星数曲线

```mermaid
xychart-beta
    title "hilmifuadi/ai-skills 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-19", "2026-12-22", "2026-12-24"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-04 3 → 2026-12-24 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `2d1b547ea863` · [字段定义](../../DATASET.md)*
