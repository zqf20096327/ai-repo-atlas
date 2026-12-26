# Abrechen2/sublarr

⭐ 55 · Python · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/Abrechen2/sublarr) · [官网](https://sublarr.de) · 个人维护 · 中文 README

**自托管字幕管理器：为 Sonarr/Radarr 媒体库查找、修复并翻译字幕**

面向动漫与媒体库的自托管字幕管理器：接入 28 个字幕站点适配器与 43 个可选目录源，按 ASS 优先评分下载字幕，提供集数校验、编码修复、同步与格式转换工具。可对接 Sonarr/Radarr webhook 或独立监视媒体文件夹并读取 .nfo。2.0 的 Subtitle Studio 支持用 Whisper 起草对白、翻译并在波形上校时，翻译后端可选 Ollama、DeepL 等 11 种，默认关闭。通过 Docker Compose 部署，单共享密码、无多用户账户。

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

- 28 个内置字幕站点适配器与 ASS 优先评分，含每集校验与错误集修复
- Subtitle Studio：Whisper 起草、双语对照翻译、波形校时、ASS/SRT 导出
- 支持 Sonarr/Radarr webhook、Jellyfin/Emby/Plex/Kodi 库刷新与 Shoko AniDB 匹配
- 翻译后端可选 Ollama、DeepL、LibreTranslate、OpenAI 兼容端点等，默认关闭

## 适用场景

- 为家庭服务器上的动漫库自动搜索并下载匹配字幕
- 修复编码错乱或集数错配的字幕文件并转存 UTF-8
- 用本地或云端翻译后端为字幕补全缺失翻译
- 在 Plex/Jellyfin 下载字幕后自动触发媒体库刷新

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L21: Sublarr is a self-hosted subtitle manager for anime and media libraries. It searches subtitle providers, scores the
> L112: Off by default. Turn it on in *Settings → Translation* and configure a backend: Ollama, DeepL, LibreTranslate, any
> L178: - **One shared password, no user accounts.** No usernames, roles or per-user audit trail. For multi-user setups pu

## 星数曲线

```mermaid
xychart-beta
    title "Abrechen2/sublarr 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-18", "2026-12-21", "2026-12-26"]
    y-axis "stars" 50 --> 56
    line [51, 52, 53, 55, 55]
```

2026-11-27 51 → 2026-12-26 55（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1352fd730e06` · [字段定义](../../DATASET.md)*
