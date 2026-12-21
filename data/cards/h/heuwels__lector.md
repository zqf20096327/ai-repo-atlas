# heuwels/lector

⭐ 68 · TypeScript · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/heuwels/lector) · [官网](https://lector.dev) · 个人维护

**语言学习阅读器：EPUB/YouTube 伴读、点词翻译、SRS 与 Anki 同步**

开源语言学习阅读工具，导入 EPUB 或 YouTube 字幕等阅读材料，点击单词查看翻译并保存，通过完形填空形式的间隔重复练习生词，可将词汇发送至 Anki（提供 Lector Sync 附加组件）。自托管版本用一个 Docker Compose 文件启动，数据存于单个 SQLite 文件，支持多用户与 OIDC、备份、REST API 与 MCP；也有官方托管版 Lector Cloud。安装可由 AI 编码代理（Claude Code/Codex 等）按内置流程代为完成。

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

- 点词翻译并保存生词，以完形填空形式做间隔重复练习
- Anki 同步（Lector Sync 附加组件）
- Docker Compose 一文件自托管，数据存单个 SQLite 文件
- 支持 AI 编码代理辅助安装及 REST API/MCP 接入

## 适用场景

- 自托管一个私有的语言阅读与生词管理平台
- 把阅读中遇到的生词批量同步到 Anki 复习
- 通过 EPUB 和 YouTube 字幕做沉浸式阅读学习

## 场景标签

 · 领域:教育/语言学习工具

## 证据(README 行号)

> L3: Lector is a language-learning reader. It is an open-source alternative to
> L7: Import the text that you want to read. Tap a word for a translation. Save it.
> L31: ## Set up with an AI agent

## 星数曲线

```mermaid
xychart-beta
    title "heuwels/lector 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 57 --> 69
    line [58, 60, 61, 62, 64, 65, 64, 65, 66, 67, 68]
```

2026-11-22 58 → 2026-12-21 68（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b6fba7988e4f` · [字段定义](../../DATASET.md)*
