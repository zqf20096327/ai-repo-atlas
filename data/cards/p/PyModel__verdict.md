# PyModel/verdict

⭐ 220 · Swift · MIT · 推送 2026-12-30 · [GitHub](https://github.com/PyModel/verdict) · [官网](https://verdict.pymodel.com/) · 组织维护

**在 Apple Silicon Mac 本地运行 Decider 决策模型并提供决策 API**

macOS 菜单栏应用，在本地运行 Decider v1.3 决策模型，并在 localhost 提供 Decisions API。用户将文本、PDF 或图片连同问题发送至 /v1/decisions，获得每个候选答案的概率，结果按问题分组输出 JSON。支持是/否问答、标签选择、打分，问题可存为模板；支持 CSV/JSONL 批量决策、暂停恢复、双模型对比，最多 32 张图片输入，并通过 MCP 连接供 agent 核验声明。提供 Python 与 TypeScript 客户端 SDK，应用以 .dmg 安装包分发。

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

- 本地运行 Decider v1.3，提供 /v1/decisions 决策 API 输出各答案概率
- 支持文本、PDF 与最多 32 张图片输入
- CSV/JSONL 批量决策，可暂停恢复并对比两个模型
- 通过 Verdict MCP 供 coding agent 连接核验声明，附 Python/TypeScript SDK

## 适用场景

- 对客户评论本地判断产品是否存在缺陷及严重程度
- 在自己应用或 coding agent 中接入本地决策 API，不发送数据到云端
- 用 CSV 批量运行判定任务并比较不同模型表现

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L14: Verdict answers questions about text, PDFs and images locally on your Mac.
> L39: 2. Send both to `/v1/decisions`.
> L99: patches/    Changes to llama.cpp for the Decisions API

## 星数曲线

```mermaid
xychart-beta
    title "PyModel/verdict 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-19", "2026-12-31", "2027-01-01"]
    y-axis "stars" 6 --> 239
    line [25, 118, 117, 120, 121, 219, 220, 219, 220, 220]
```

2026-12-03 25 → 2027-01-01 220（+195）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b618f531f07d` · [字段定义](../../DATASET.md)*
