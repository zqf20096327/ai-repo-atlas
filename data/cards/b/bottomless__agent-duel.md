# bottomless/agent-duel

⭐ 102 · TypeScript · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/bottomless/agent-duel) · [官网](https://agentduel.com) · 组织维护

**编码 agent 对决评测的桌面应用：盲测投票生成排行榜**

Electron 桌面应用，让两个随机抽取的模型在本地仓库副本上执行同一编码任务，用户在模型名揭晓前盲选胜者或平局，胜者结果可直接并入自己的仓库；另有单 agent 模式。投票汇入公开排行榜。执行在本地完成（daemon、Arena runtime、SQLite 记录），官方下载版模型调用经 Agent Duel 云服务转发至 OpenRouter，云服务闭源；本地开发可用自带 OpenRouter key 的 BYOK 模式。提供 macOS/Windows/Linux 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 盲测对决流程：同 prompt、同工具，边随机，投票后揭晓模型名
- 胜者代码直接应用到本地仓库，支持 Difference 摘要与 Files changed 查看
- 本地执行架构：daemon + Arena runtime，SQLite 存储 arena 历史
- 官方版含免费推理，BYOK 版可使用自己的 OpenRouter key

## 适用场景

- 对多个编码模型做盲测对比并选出适合自己任务的
- 为编码任务挑选 agent 后继续其产出的代码
- 查看公开排行榜了解模型表现

## 场景标签

`模型评测` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A desktop app for head-to-head coding agent battles, with single-agent mode and free inference. Pick the winning ag
> L23: **2. Two models, drawn at random.** Both get the same prompt, tools and system prompt, and each works in its own co
> L31: **4. Vote.** Keep one result or call a tie, before either model is named.

## 星数曲线

```mermaid
xychart-beta
    title "bottomless/agent-duel 星数(近 19 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 29 --> 108
    line [35, 43, 46, 52, 61, 65, 69, 70, 71, 74, 78, 87, 90, 96, 97, 100, 101, 102, 102]
```

2026-11-11 35 → 2026-12-10 102（+67）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `309f653984de` · [字段定义](../../DATASET.md)*
