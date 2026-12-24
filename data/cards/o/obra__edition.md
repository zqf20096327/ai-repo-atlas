# obra/edition

⭐ 74 · Go · MIT · 推送 2026-12-19 · [GitHub](https://github.com/obra/edition) · 个人维护

**自托管 RSS/Atom 阅读器：AI 聚合同事件报道为中立交引简报**

单用户自托管 RSS/Atom 订阅阅读器，将多来源重叠报道聚类为一张带内联引文的故事卡，按时段生成日期化 Front Page，并支持用自然语言提示词创建自定义主题流。核心为单个 Go 静态二进制加内嵌 React/TS 前端，后端为纯 Go SQLite（WAL 模式、FTS5 全文检索、进程内向量索引）。基础订阅与稍后读功能无需 AI key；简报生成、主题发现等 AI 功能依赖可配置的模型网关，key 未设置时 AI 任务暂停。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多来源重叠报道聚类为单一带引文的故事简报
- 纯 Go SQLite 单文件存储，含 FTS5 全文检索与 int8 量化向量索引
- AI 模型与提供商经环境变量运行时可配置，支持 ollama
- 离线优先 PWA、OPML 导入导出与 FreshRSS 历史迁移

## 适用场景

- 把多个订阅源对同一事件的重复报道折叠成一张简报
- 用自然语言提示词定义并预览自定义主题流
- 无外网 AI key 也能做基础订阅阅读与稍后读

## 场景标签

 · 领域:信息聚合/阅读工具

## 证据(README 行号)

> L3: Edition is a fast, self-hosted, single-user RSS and Atom feed reader built to make heavy subscription lists calm and
> L19: - **Built-in Read It Later:** Paste any public article URL into **Saved** with an optional note, or capture links v
> L62: An agent can follow `llms.txt` on your behalf. Feed reading and Read It Later work without a LunaRoute key. Add one

## 星数曲线

```mermaid
xychart-beta
    title "obra/edition 星数(近 16 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-24"]
    y-axis "stars" 0 --> 81
    line [4, 6, 11, 13, 36, 48, 54, 63, 65, 66, 68, 69, 70, 72, 74, 74]
```

2026-11-29 4 → 2026-12-24 74（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `239ac64a0c88` · [字段定义](../../DATASET.md)*
