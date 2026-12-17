# loupistai/loupist

⭐ 122 · Rust · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/loupistai/loupist) · [官网](https://loupist.com) · 组织维护

**面向投资者的本地优先 AI 投研桌面应用**

一个运行在用户机器上的自主投研 Agent，覆盖美股、韩股及全球市场研究。核心机制包括三类持久记忆（Sources 保留引用原文、World 时序知识图谱、Lens 方法页），对答案中的每个数字自动与来源段落或本地离线 Python 计算核对并内联标记差异。支持并行研究会话、定时简报与零 AI 阈值检查，数据连接均为只读，无券商下单能力。模型接入采用自带账号/API key/本地模型方式，无遥测与云同步。声明仅为研究软件，不构成投资建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Sources/World/Lens 三层持久记忆，跨会话累积研究结论
- 答案数字自动与来源或离线 WASI Python 计算核对并标记差异
- 并行研究会话与定时简报/检查/学习程序
- 自带 AI 接入：订阅账号、API key、20+ 供应商及本地模型

## 适用场景

- 持续跟踪公司基本面并保留每条结论的证据链
- 对财报数字做自动核验与离线计算
- 配置晨间/晚间自动简报与事实变动监控
- 美股与韩股市场的本地化投资研究

## 场景标签

`金融量化` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L5: **An autonomous, local-first AI investing agent that continuously learns on its own.**
> L7: Loupist runs on your machine, researches US, Korean, and global markets, checks every figure against its source, and
> L32: |**Numbers**|Unverified figures in prose|Checks every figure against its source passage or offline Python calculati

## 星数曲线

```mermaid
xychart-beta
    title "loupistai/loupist 星数(近 13 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17"]
    y-axis "stars" 0 --> 133
    line [4, 6, 8, 9, 67, 78, 82, 83, 85, 114, 121, 122, 122]
```

2026-11-25 4 → 2026-12-17 122（+118）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `4bc1adebc261` · [字段定义](../../DATASET.md)*
