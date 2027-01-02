# heuwels/lector

⭐ 74 · TypeScript · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/heuwels/lector) · [官网](https://lector.dev) · 个人维护

**自托管语言学习阅读器：EPUB/文本点词翻译、SRS 与 Anki 同步**

定位为 LingQ 与 Clozemaster 的开源替代，支持 Lector Cloud 托管或单文件 Docker Compose 自托管。核心流程：导入 EPUB/Markdown/纯文本或粘贴文本，显示 CEFR 难度与已识词比例，LLM 可将过难文本简化到用户水平；点词翻译并保存，通过填空 SRS 练习并可同步到 Anki。数据存于单个 SQLite 文件；支持多用户与 OIDC、REST API 与 MCP、备份；另提供 AI agent 自动安装流程（Claude Code 插件、Codex/Grok Build 技能或通用提示词）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- EPUB/Markdown/纯文本导入，点词翻译并保存生词
- 填空式间隔重复练习与 Anki 同步（Lector Sync 插件）
- LLM 将超难度文本简化到用户水平，显示 CEFR 等级与识词率
- AI agent 辅助安装：Claude Code 插件 / Codex、Grok Build 技能 / 通用提示词

## 适用场景

- 读外文电子书时点词查义并积累生词
- 把生词做成 Anki 卡片长期复习
- 自托管一套私人语言学习阅读环境，数据自己掌控

## 场景标签

 · 领域:教育/语言学习工具

## 证据(README 行号)

> L3: Lector is a language-learning reader. It is an open-source alternative to
> L9: is too hard, an LLM can simplify it to your level.
> L31: docker compose up -d

## 星数曲线

```mermaid
xychart-beta
    title "heuwels/lector 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2027-01-01", "2027-01-02"]
    y-axis "stars" 63 --> 75
    line [64, 65, 64, 65, 66, 67, 68, 69, 71, 72, 74, 74]
```

2026-12-04 64 → 2027-01-02 74（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5df92397abfe` · [字段定义](../../DATASET.md)*
