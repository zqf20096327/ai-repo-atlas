# guillaumemeyer/watermarks-remover

⭐ 31,085 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/guillaumemeyer/watermarks-remover) · 个人维护

**去除自有内容中多厂商 AI 水印的 Agent 技能与本地服务**

以 Agent skill 加 stdlib Python HTTP 服务的形式，对用户自有的文本与文件做 AI 出处标记（provenance marks）的清除：A 层用确定性 Python 脚本处理不可见 Unicode/bidi/标签字符，B 层对统计型文本水印走 agent 改写加可选 hook，文件层清除 C2PA/EXIF/XMP 等元数据，覆盖 PNG/PDF/DOCX/MP4 等多种格式。技能本身是 HTTP 薄客户端，宿主 agent 无需 Python；提供 Claude Code plugin marketplace、Codex、Cursor、Grok 等多宿主安装方式，服务仅需 Python 3.10+ 标准库。文档注明 hook 无法改写聊天消息，只能确定性处理 agent 写入的文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.1 天,年发版 9,53 位贡献者
- 涨星:近 1 天 **+94**(自 20261016 起算)
- 安装:pypi 包 `pytest` 月下载 761,970,029
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / OLLAMA

## 能力要点

- 三层清除：Unicode/标签字符、统计型文本水印、C2PA/EXIF/XMP 文件元数据
- 覆盖 Claude/Gemini SynthID/Mistral/OpenAI/open-LLM 等类别的标记
- 技能为 HTTP 薄客户端，服务仅依赖 Python 3.10+ stdlib，无第三方依赖
- 支持 Claude Code plugin marketplace、Codex、Cursor、Grok、claude.ai 上传等多宿主安装

## 适用场景

- 清除自己生成的 AI 文稿中的隐藏水印字符
- 发布前清除图片/PDF/视频中的 C2PA 等元数据
- 用 Claude Code hook 在文件写入时自动检查并清除标记

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L14: Agent skill + stdlib Python service to strip **multi-vendor AI provenance marks** from text and files — for privacy
> L20: |**Files**|C2PA / EXIF / XMP / doc props|PNG, JPEG, WebP, AVIF, HEIC, BMP, GIF, TIFF, SVG, PDF, DOCX, XLSX, PPTX, E
> L22: Vendors / ecosystems (class-level): **Claude**, **Gemini / SynthID-Text**, **Mistral / Keyrings + TextOrca**, **Ope

## 星数曲线

```mermaid
xychart-beta
    title "guillaumemeyer/watermarks-remover 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 27976 --> 31367
    line [28258, 28670, 28861, 28977, 29068, 29180, 29306, 29456, 29566, 29695, 29744, 29799, 29898, 30108, 30192, 30270, 30348, 30445, 30560, 30628, 30733, 30789, 30837, 30911, 30996, 31049, 31085]
```

2026-11-25 28,258 → 2026-12-24 31,085（+2,827）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `203ba9f229a9` · [字段定义](../../DATASET.md)*
