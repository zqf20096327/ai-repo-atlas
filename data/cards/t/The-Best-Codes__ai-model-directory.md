# The-Best-Codes/ai-model-directory

⭐ 46 · TypeScript · 推送 2026-12-24 · [GitHub](https://github.com/The-Best-Codes/ai-model-directory) · [官网](https://modeldirectory.dev) · 个人维护

**为开发者提供自动更新的 34,000+ AI 模型元数据目录**

以 TOML 文件树组织、每小时由 GitHub Actions 自动抓取刷新的 AI 模型元数据目录，收录超过 230 个 provider 的 34,000+ 模型，字段覆盖定价、上下文窗口、输入输出模态、功能标志、知识截止日期与开放权重等；每个 provider 有独立适配器，数据经 Zod 严格校验后落盘，并生成聚合的 all.json/all.min.json。支持通过 metadata.toml 自定义合并、继承与保留条目，面向需要全量模型元数据的应用开发者。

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

- 每小时 GitHub Actions 自动抓取刷新，覆盖 230+ provider、34,000+ 模型
- 统一 schema 覆盖定价、上下文限制、模态、功能标志、开放权重等字段
- metadata.toml 支持 manual_data/extends/priorities/preserve 自定义元数据
- 多条安全措施：硬编码 endpoint、Zod 校验、ID 规范化、60 秒超时等

## 适用场景

- 为多模型接入的应用查询各模型定价与上下文窗口
- 为模型路由或计费逻辑提供默认元数据来源
- 对特定模型补充或覆盖抓取到的元数据

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L6: The AI model directory is the most comprehensive, automatically updated list of AI models and their metadata like pr
> L21: A GitHub Actions workflow runs every hour and re-fetches model metadata from every supported provider (OpenRouter, 

## 星数曲线

```mermaid
xychart-beta
    title "The-Best-Codes/ai-model-directory 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-10", "2026-12-16", "2026-12-25"]
    y-axis "stars" 44 --> 47
    line [45, 46, 45, 46, 46]
```

2026-11-26 45 → 2026-12-25 46（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `d5475f086a14` · [字段定义](../../DATASET.md)*
