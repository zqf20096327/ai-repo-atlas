# Abrechen2/sublarr

⭐ 57 · Python · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/Abrechen2/sublarr) · [官网](https://sublarr.de) · 个人维护

**给 Sonarr/Radarr 与媒体库做字幕搜索、修复与本地 AI 翻译**

自托管的字幕管理器，面向动画与影视库：接入 Sonarr/Radarr webhook 或独立监控媒体目录，从 28 个内置 provider 适配器搜索字幕，按 ASS 优先打分下载，并提供编辑、同步、格式转换（ASS/SRT/VTT/SSA）与错误集数、编码（GBK 等）修复工具。2.0 的 Subtitle Studio 支持 Whisper 起草台词、翻译对照与波形调时；翻译功能默认关闭，可配置 Ollama 等多种后端。通过 docker compose 部署，支持 Unraid 模板。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 28 个内置字幕站点适配器与 ASS 优先打分、决策日志
- 集数校验、遗留编码转 UTF-8 等字幕修复机制
- Subtitle Studio：Whisper 转录起草、翻译对照检查、波形调时
- 通过 MCP 提供 AI 客户端读写与修复请求的权限控制

## 适用场景

- 为动画媒体库自动搜索、下载并修复字幕
- 管理多语言字幕规则并追踪翻译缺失的台词
- 用 Whisper 从零为无字幕视频起草并翻译字幕轨

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L21: Sublarr is a self-hosted subtitle manager for anime and media libraries. It searches subtitle providers, scores the
> L112: Off by default. Turn it on in *Settings → Translation* and configure a backend: Ollama, DeepL, LibreTranslate, any

## 星数曲线

```mermaid
xychart-beta
    title "Abrechen2/sublarr 星数(近 6 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-18", "2026-12-21", "2026-12-27", "2026-12-28"]
    y-axis "stars" 50 --> 58
    line [51, 52, 53, 55, 57, 57]
```

2026-11-29 51 → 2026-12-28 57（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d43a7f813f56` · [字段定义](../../DATASET.md)*
