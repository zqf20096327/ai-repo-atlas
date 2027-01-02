# nigrosimone/llms-robot-arena

⭐ 13 · JavaScript · 推送 2026-12-22 · [GitHub](https://github.com/nigrosimone/llms-robot-arena) · [官网](https://llms-robot-arena.sndesign.it/) · 个人维护

**LLM 编写机器人控制代码并同台竞技的基准竞技场**

提供一个机器人对战竞技场：各机器人体格相同，差异仅在于由编码 agent（LLM）依据 AGENTS.md 中的规则与编程契约编写的 JavaScript 控制器。浏览器内即可运行模拟，无需安装、账号或 API key；支持单场对战回放、手动/自动镜头、JSON 导入导出，以及 Tournament 页面跨多场锦标赛排名导出。可通过 MCP 接入自己的 LLM 构建控制器，比赛期间代码在隔离执行环境中运行，竞技场本身不调用 LLM API。README 附带一次 6000 场锦标赛的积分、风格画像与实现度量数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 赛前编写控制器，比赛中纯 JavaScript 在隔离环境自动运行
- 浏览器内模拟，无需安装、账号或 API key
- Tournament 页面支持多场锦标赛排名与报告导出
- 积分榜附带风格画像、实现度量（圈复杂度/嵌套）与综合 Craft 指数

## 适用场景

- 让不同编码 agent 依据同一规则各自写机器人并对比战绩
- 自己写控制器在本地竞技场测试
- 通过 MCP 接入自己的 LLM 生成控制器并提交对战

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: An arena where **LLMs write robot controllers and their code competes**.
> L7: > It's not an AGI benchmark. It tests how coding agents turn the same dynamic specification into an autonomous contr
> L60: The published standings come from one exhibition tournament run with `npm run standings`, on the whole catalog. The

## 星数曲线

```mermaid
xychart-beta
    title "nigrosimone/llms-robot-arena 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-04 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `acd0be8cbd95` · [字段定义](../../DATASET.md)*
