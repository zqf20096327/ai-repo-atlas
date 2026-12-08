# Abrechen2/sublarr

⭐ 52 · Python · GPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/Abrechen2/sublarr) · [官网](https://sublarr.de) · 个人维护

**面向动漫媒体库的自托管字幕管理器，支持本地 AI 翻译**

Sublarr 是一个自托管的字幕管理器，面向动漫与媒体库：搜索多个字幕站（28 个内置适配器）、按 ASS 优先规则打分、下载最佳匹配，并提供编辑、同步、格式转换与修复工具。可通过 webhooks 对接 Sonarr/Radarr，也可独立运行监视媒体文件夹并读取 .nfo 元数据。翻译功能默认关闭，需在设置中启用并配置 Ollama、DeepL 等后端。Docker 是官方支持的安装方式；单实例、单密码，无多用户账户。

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

- 28 个内置字幕源适配器与 43 个可选目录源
- 集数校验与编码修复（旧编码转 UTF-8）
- 动漫感知匹配（AniDB 绝对集数、ASS 特效轨、配音字幕识别）
- 翻译功能支持 Ollama 等多种可配置后端

## 适用场景

- 为动漫库自动搜索下载并修复字幕
- 通过 Sonarr/Radarr webhooks 自动响应导入事件
- 对缺失字幕的视频进行本地 AI 翻译

## 场景标签

 · 领域:媒体工具/家庭影院

## 证据(README 行号)

> L21: Sublarr is a self-hosted subtitle manager for anime and media libraries. It searches subtitle providers, scores the
> L88: Off by default. Turn it on in *Settings → Translation* and configure a backend: Ollama, DeepL, LibreTranslate, any 
> L155: - **Docker is the supported path.** Running from source is for development; bare-metal installs are not tested.

## 星数曲线

```mermaid
xychart-beta
    title "Abrechen2/sublarr 星数(近 6 点)"
    x-axis ["2026-11-08", "2026-11-13", "2026-11-18", "2026-11-25", "2026-12-02", "2026-12-08"]
    y-axis "stars" 47 --> 53
    line [48, 49, 50, 51, 52, 52]
```

2026-11-08 48 → 2026-12-08 52（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `6c4a931b41dd` · [字段定义](../../DATASET.md)*
