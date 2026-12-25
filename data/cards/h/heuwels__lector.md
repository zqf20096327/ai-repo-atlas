# heuwels/lector

⭐ 72 · TypeScript · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/heuwels/lector) · [官网](https://lector.dev) · 个人维护

**语言学习阅读器：EPUB/YouTube 点词翻译与 Anki 同步**

Lector 是开源语言学习阅读器，定位为 LingQ 与 Clozemaster 的替代品。用户导入想读的文本（EPUB、YouTube），查看 CEFR 难度与生词覆盖率，点击单词获取翻译并保存，通过完形填空式 SRS 练习并同步到 Anki。文本过难时可调用 LLM 按用户水平简化。部署方式为单文件 Docker Compose 自托管（数据存单个 SQLite 文件），或使用官方托管的 Lector Cloud；另提供 Claude Code 插件、Codex/Grok 技能及通用提示词由 AI agent 完成安装。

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

- EPUB 与 YouTube 内容导入，点击单词翻译并保存进 SRS
- 完形填空式间隔重复练习与 Anki Sync 附加组件
- LLM 可将过难文本简化到用户水平
- 支持 Claude Code 插件、agent 技能与 REST API/MCP

## 适用场景

- 自托管一个私有的语言学习阅读环境
- 读外语文章时点词查义并积累生词卡组
- 把阅读中保存的生词同步到 Anki 复习
- 让 AI 编码 agent 代为完成服务器部署

## 场景标签

 · 领域:教育/语言学习工具

## 证据(README 行号)

> L3: Lector is a language-learning reader. It is an open-source alternative to
> L8: its words that you know. If a text is too hard, an LLM can simplify it to your
> L11: Tap a word for a translation. Save it. Practise it. Send it to Anki.
> L25: You need Docker with Compose 2.24 or later.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c2259fbfe291` · [字段定义](../../DATASET.md)*
