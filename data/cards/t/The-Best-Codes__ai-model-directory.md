# The-Best-Codes/ai-model-directory

⭐ 46 · TypeScript · 推送 2026-12-04 · [GitHub](https://github.com/The-Best-Codes/ai-model-directory) · [官网](modeldirectory.dev) · 个人维护

**自动更新的 22,000+ AI 模型元数据目录**

以 TOML 文件树与生成的 JSON 形式发布的 AI 模型元数据目录，收录超过 125 个 provider 的 22,000+ 模型，字段涵盖定价、上下文窗口、模态、功能开关、知识截止日期等。GitHub Actions 每小时从各 provider API 抓取并通过 Zod schema 校验后写入；用户可用 metadata.toml 覆盖、继承（extends）与保留（preserve）条目。面向需要模型元数据做接入、路由或计费参考的开发者，README 明确提示数据来自第三方 provider，不应视为完全可信。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 收录 22,000+ 模型、125+ provider 的定价/上下文/模态等元数据
- GitHub Actions 每小时自动抓取并经 Zod 严格 schema 校验
- metadata.toml 支持手动覆盖、extends 继承与 preserve 保留
- 输出 TOML 树及聚合的 all.json / all.min.json

## 适用场景

- 为应用接入多家模型时查询定价与上下文窗口
- 做模型路由或计费决策时作为元数据来源
- 自定义继承与覆盖模型元数据条目

## 场景标签

 · 领域:LLM 基础设施/模型元数据目录

## 证据(README 行号)

> L6: The AI model directory is the most comprehensive, automatically updated list of AI models and their metadata like pr
> L21: A GitHub Actions workflow runs every hour and re-fetches model metadata from every supported provider (OpenRouter, 

## 星数曲线

```mermaid
xychart-beta
    title "The-Best-Codes/ai-model-directory 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-18", "2026-11-27", "2026-12-05"]
    y-axis "stars" 41 --> 47
    line [44, 42, 44, 46, 45, 46, 46]
```

2026-11-02 44 → 2026-12-05 46（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `87a5c93da928` · [字段定义](../../DATASET.md)*
