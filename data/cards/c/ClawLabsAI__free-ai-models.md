# ClawLabsAI/free-ai-models

⭐ 345 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ClawLabsAI/free-ai-models) · [官网](https://www.zerolimitai.com/developers?utm_source=github&utm_medium=repo_about) · 组织维护

**每日更新的免费 LLM API 排名清单与数据接口**

以列表形式收录当前可用的免费 LLM API，每日由仓库内 score.js 脚本按公开基准与 LM Arena 评分重算排序，并将结果与输入快照输出为 data/models.json。每条记录标注实际服务方、是否用提示词训练、保留时长、上下文/输出上限、工具支持与实时可用状态。附各免费供应商的 base_url 与限额表，id 采用 OpenRouter 格式，可直接用于 OpenAI SDK、LiteLLM 及 Cline 等编码工具；维护者另运营 ZeroLimitAI 路由服务。读取无需密钥，重新生成需 node 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每日自动重算的质量排序，方法与输入全部公开可复现
- 标注每个免费端点服务方是否用提示词训练及保留时长
- data/models.json 稳定 URL 供程序消费，每日快照留存
- 汇总 OpenRouter/Groq/Google AI Studio 等免费限额与限制表

## 适用场景

- 选免费模型 API 时查看每日排名与可用性
- 程序化读取 models.json 按条件筛选无训练用途的模型
- 查询各家免费额度、base_url 与数据政策后再接线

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
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 294 --> 349
    line [298, 301, 300, 304, 307, 308, 312, 315, 316, 317, 318, 320, 322, 323, 324, 325, 329, 330, 333, 336, 338, 342, 345]
```

2026-12-01 298 → 2026-12-30 345（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `2f940de97561` · [字段定义](../../DATASET.md)*
