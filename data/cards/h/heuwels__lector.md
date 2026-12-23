# heuwels/lector

⭐ 69 · TypeScript · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/heuwels/lector) · [官网](https://lector.dev) · 个人维护

**自托管语言学习阅读器：EPUB/YouTube 点词翻译、填空复习、Anki 同步**

开源语言学习阅读器，定位为 LingQ 和 Clozemaster 的替代品，可用 Lector Cloud 托管版或通过一份 Docker Compose 文件自托管。流程为导入待读文本，点词查看翻译并保存，进行填空式练习，再同步到 Anki；自托管数据存于单个 SQLite 文件。README 另提供三种 AI agent 辅助安装路径：Claude Code 插件、Codex/Grok Build 技能、通用提示词，均执行同一安装流程文档。文档覆盖多用户与 OIDC、备份、REST API 与 MCP。数据来源注明 Tatoeba、Wiktionary、Wikipedia 等。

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

- EPUB 与 YouTube 导入，点词翻译并保存为生词
- 填空式 SRS 练习与 Anki 同步（Lector Sync 附加组件）
- 一份 Docker Compose 文件即可自托管，数据存单个 SQLite 文件
- 提供 AI agent 辅助安装（Claude Code 插件/技能文件/通用提示词）

## 适用场景

- 通过阅读 EPUB 或看 YouTube 视频做沉浸式语言学习
- 把查过的生词自动生成 Anki 卡片复习
- 在家自托管一个多用户语言学习服务

## 场景标签

 · 领域:语言学习工具

## 证据(README 行号)

> L3: Lector is a language-learning reader. It is an open-source alternative to
> L20: You need Docker with Compose 2.24 or later.
> L93: npm run dev:api   # Hono API on :3457

## 星数曲线

```mermaid
xychart-beta
    title "heuwels/lector 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23"]
    y-axis "stars" 57 --> 70
    line [58, 60, 61, 62, 64, 65, 64, 65, 66, 67, 68, 69]
```

2026-11-24 58 → 2026-12-23 69（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d5c2b2d0d45c` · [字段定义](../../DATASET.md)*
