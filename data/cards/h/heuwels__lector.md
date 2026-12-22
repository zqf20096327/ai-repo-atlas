# heuwels/lector

⭐ 68 · TypeScript · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/heuwels/lector) · [官网](https://lector.dev) · 个人维护

**自托管语言学习阅读器：EPUB/YouTube 点词翻译与 SRS 记忆**

Lector 是开源语言学习阅读工具，定位为 LingQ 与 Clozemaster 的自托管替代：导入 EPUB/文本阅读，点词翻译并保存，通过完形填空式 SRS 练习，并可经 Anki 同步插件同步卡片。数据存于单个 SQLite 文件，支持多用户与 OIDC、备份、REST API 与 MCP。官方提供 Lector Cloud 托管版，自托管需 Docker Compose 2.24+，一条 compose 文件启动；另提供 AI agent 引导安装流程（Claude Code 插件/Codex/Grok skill）与源码开发方式。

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

- EPUB/YouTube 阅读 + 点词翻译 + 完形填空 SRS + Anki 同步
- 自托管数据存于单个 SQLite 文件，支持多用户与 OIDC
- 提供 AI agent 引导安装（Claude Code 插件、Codex/Grok skill、通用提示词）
- REST API 与 MCP 支持，云端版与自托管双路径

## 适用场景

- 通过阅读外文内容并点词建卡积累词汇
- 把生词卡片同步到 Anki 做间隔复习
- 自托管一个私有语言学习平台并与家人朋友多用户共用

## 场景标签

 · 领域:教育/语言学习工具

## 证据(README 行号)

> L3: Lector is a language-learning reader. It is an open-source alternative to
> L7: Import the text that you want to read. Tap a word for a translation. Save it.

## 星数曲线

```mermaid
xychart-beta
    title "heuwels/lector 星数(近 12 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 57 --> 69
    line [58, 60, 61, 62, 64, 65, 64, 65, 66, 67, 68, 68]
```

2026-11-23 58 → 2026-12-22 68（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `c4a9065f9d40` · [字段定义](../../DATASET.md)*
