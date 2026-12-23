# MeganSuen/deepblue-intelligence

⭐ 7 · JavaScript · 推送 2026-12-15 · [GitHub](https://github.com/MeganSuen/deepblue-intelligence) · 个人维护 · 中文 README

**面向银行科技金融团队的移动端情报与商机发现助手**

面向科技银行团队（总行管理层、行业分析师、客户经理）的移动端 AI Agent，以微信小程序形态交付。覆盖政策、同业动态与行业资讯：基于角色/地域/行业偏好的个性化信息流排序（7 个领域词典、8 万+条目）、按角色视角生成的每日简报、流式问答研究（标准/深度模式），以及证据锚定的商机发现——AI 抽取经营信号后由确定性规则做产品匹配，输出附事实、适用条件与建议步骤的商机，一键转入人工跟进任务。知识检索通过只读适配器接入独立 SimBank 知识库，材料以可折叠引用面板呈现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个领域词典、8 万+条目支持的信息流排序与角色权重矩阵
- 证据锚定 RAG：引用面板展示供给模型的材料与来源关系
- AI 抽取经营信号 + 确定性规则匹配金融产品，人工可采纳/编辑/驳回
- Node.js 流式问答、SQLite 事件存储、人机协同质量检查

## 适用场景

- 按角色与行业偏好筛选政策、同业与行业情报
- 就政策事件追问银行可切入的服务机会
- 从报道中发现潜在客户并转入跟进任务
- 总行/分析师/客户经理按各自视角读同一份简报

## 场景标签

`RAG` `推荐系统` · 领域:知识与检索

## 证据(README 行号)

> L11: DeepBlue Intelligence is a mobile AI agent for technology banking teams. It covers policy, peer-bank activity and i
> L66: Start with a question or quote an intelligence item and follow up about the same event. Standard mode suits focused
> L113: - **Separate knowledge, assessment and decisions.** A read-only adapter uses the independent knowledge base’s Pyth

## 星数曲线

```mermaid
xychart-beta
    title "MeganSuen/deepblue-intelligence 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2 --> 8
    line [3, 5, 7, 7]
```

2026-12-18 3 → 2026-12-23 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `860587b4acd9` · [字段定义](../../DATASET.md)*
