# ClawLabsAI/free-ai-models

⭐ 338 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ClawLabsAI/free-ai-models) · [官网](https://www.zerolimitai.com/developers?utm_source=github&utm_medium=repo_about) · 组织维护

**每日更新的免费 LLM API 排名清单，附可复算评分脚本**

以清单+数据形式维护的免费 LLM API 目录：models.json 每日由 GitHub Action 重新生成并保留每日快照，评分方法为纯函数脚本 score.js，输入来自公开 benchmark 指数与 LM Arena 评分，按 55/45 混合，缺失时按家族或参数量折算估计值。每条记录标注服务方数据政策（是否用提示词训练、保留时长）、上下文窗口、工具调用支持与实时可用状态。MIT 许可，克隆后可通过 npm 命令重跑评分并提交权重修改。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每日重新生成的 models.json 数据文件与每日快照历史
- 可读取、可重跑的开源评分脚本（benchmark+Arena 混合，缺失时折算估计）
- 每条记录标注服务方是否用提示词训练及保留时长
- README 列出各免费提供商的 base URL、限额与数据政策表

## 适用场景

- 选免费 API 时查看哪些服务方会用我的提示词训练
- 用 jq/curl 直接读取 JSON 取当前支持工具调用且不训练的最高分模型
- 把 OpenRouter 模型 id 用到 Cline/Aider 等编码工具里
- 修改评分权重后重跑脚本对比排名

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L10: **A daily-updated list of every free AI model (free LLM API) available right now,
> L26: - **It is data, not just a page.** `data/models.json` is
> L180: The whole method is `scoring/score.js` (pure: no network,

## 星数曲线

```mermaid
xychart-beta
    title "ClawLabsAI/free-ai-models 星数(近 23 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 290 --> 342
    line [294, 296, 298, 301, 300, 304, 307, 308, 312, 315, 316, 317, 318, 320, 322, 323, 324, 325, 329, 330, 333, 336, 338]
```

2026-11-28 294 → 2026-12-27 338（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `87ee952ad282` · [字段定义](../../DATASET.md)*
