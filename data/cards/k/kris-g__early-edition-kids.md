# kris-g/early-edition-kids

⭐ 3 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/kris-g/early-edition-kids) · 个人维护

**为越狱 Kindle 生成每日儿童新闻简报的自托管服务**

自托管服务：每天早晨从儿童与英国新闻源中选取约六条报道，用 LLM 改写为 8 岁阅读水平并做安全检查，生成一份报纸；KOReader 插件在 Kindle 唤醒时下载并在 iPad 上也可阅读，家长仪表盘（React PWA）可查看阅读记录、隐藏/添加报道、选择模型，且次日选题会跟随阅读行为。服务器为 Node.js/TypeScript + SQLite，Docker 镜像发布于 ghcr.io，另提供 Kubernetes 示例清单。支持多儿童档案，内置配置面向英国读者（伦敦时间、英国源）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- LLM 改写新闻为 8 岁阅读水平，并由第二次 AI 调用做安全检查
- KOReader 插件在 Kindle 唤醒时取报并回报阅读记录
- 家长仪表盘可查看阅读、编辑报道、切换写作模型
- 多儿童 profiles 与 iPad 网页阅读器

## 适用场景

- 每天给孩子的 Kindle 推送适龄新闻简报
- 家长通过仪表盘跟踪孩子读了什么并调整选题
- 在家用 k3s/Docker 上跑一个家庭自托管服务

## 场景标签

`AI 写作` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L12: Early Edition Kids is a daily news brief for a child's jailbroken Kindle: a small server picks about six stories ea
> L50: - **An LLM key:** an Anthropic API key, an OpenRouter key, or both. With Claude Opus writing and checking, a paper 
> L33: |`web/`|The parent dashboard: a React PWA served by the server at `/dashboard/`.|

## 星数曲线

```mermaid
xychart-beta
    title "kris-g/early-edition-kids 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-06 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e652800a71f6` · [字段定义](../../DATASET.md)*
