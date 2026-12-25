# heuwels/lector

⭐ 72 · TypeScript · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/heuwels/lector) · [官网](https://lector.dev) · 个人维护

**自托管语言学习阅读器：EPUB/YouTube 点词翻译与 SRS 记忆卡**

Lector 是开源语言学习阅读器，定位为 LingQ 与 Clozemaster 的替代品，支持云端托管版或单文件 Docker Compose 自托管。核心流程：导入阅读文本，显示 CEFR 等级与已知词占比，LLM 可将过难文本简化至用户水平；点词翻译、保存、练习并以完形填空形式复习，可同步到 Anki。自托管数据存于单个 SQLite 文件，界面支持英/西语，文档覆盖多用户 OIDC、Tailscale、REST API 与 MCP。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- EPUB 与 YouTube 双来源阅读导入，点词翻译并保存
- LLM 按用户水平简化过难文本
- 完形填空式 SRS 复习与 Anki 同步（Lector Sync 插件）
- 单 Docker Compose 自托管，数据存单个 SQLite 文件

## 适用场景

- 自托管一个语言学习阅读与词汇积累工具
- 把阅读中遇到的生词导入 Anki 做间隔重复
- 用 LLM 把超纲阅读材料降低到自己的水平

## 场景标签

 · 领域:教育/语言学习工具

## 证据(README 行号)

> L3: Lector is a language-learning reader. It is an open-source alternative to
> L8: its words that you know. If a text is too hard, an LLM can simplify it to your
> L11: Tap a word for a translation. Save it. Practise it. Send it to Anki.

## 星数曲线

```mermaid
xychart-beta
    title "heuwels/lector 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 59 --> 73
    line [60, 61, 62, 64, 65, 64, 65, 66, 67, 68, 69, 71, 72]
```

2026-11-26 60 → 2026-12-25 72（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fe0726ad8fa8` · [字段定义](../../DATASET.md)*
