# eracle/OpenOutFind

⭐ 59 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/eracle/OpenOutFind) · [官网](https://openoutreach.app) · 个人维护

**自托管 CLI：AI 从授权数据源找并鉴定 B2B 潜客，输出带理由的 CSV**

自托管开源命令行工具，面向需要获客的 B2B 团队：用户用一句话描述产品与目标市场，LLM 据此生成搜索词，从授权数据源（BetterContact Lead Finder）翻页发现候选，再用 LLM 逐人给出是否匹配 ICP 的判定及书面理由；判定结果反馈给基于轮廓嵌入的高斯过程模型以决定下一步鉴定对象。输出为邮件群发工具可直接导入的 CSV（列名对齐 Instantly/Smartlead），付费邮箱查询按模型置信度控制消耗。不发送邮件，需自备 LLM 与数据源 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- LLM 逐人鉴定并写出选择理由，修正描述即修正判定
- best-first 搜索策略与高斯过程主动学习循环（作者声明该实验尚未证明优于随机）
- CSV 列名对齐 Instantly/Smartlead，导入无需字段映射
- 无浏览器、无社交账号、无抓取，零平台 ToS 风险面

## 适用场景

- 为新 SaaS 产品生成一批带理由的目标客户名单导入邮件工具
- 通过修改产品描述迭代 ICP，复核每条潜客的入选原因
- 只做发现与鉴定，把发送交给现有的 sequencer 工具

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L20: OpenOutFind is a **self-hosted, open-source lead finder that qualifies for you**. You describe your product and you
> L39: 4. **An LLM qualifies each candidate** against your ICP and **writes down why**. A model of your ICP (Gaussian Proc
> L130: |1|**An LLM API key**|OpenAI, Anthropic, or any OpenAI-compatible endpoint|

## 星数曲线

```mermaid
xychart-beta
    title "eracle/OpenOutFind 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18"]
    y-axis "stars" 43 --> 60
    line [44, 46, 48, 49, 50, 51, 53, 54, 55, 57, 58, 59, 59]
```

2026-11-19 44 → 2026-12-18 59（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1e28bd1af4d9` · [字段定义](../../DATASET.md)*
