# guillaumemeyer/watermarks-remover

⭐ 31,132 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/guillaumemeyer/watermarks-remover) · 个人维护

**为 AI agent 提供剥离自有内容中 AI 水印/来源标记的技能与服务**

由 agent skill 与标准库 Python HTTP 服务两部分组成：技能是薄客户端，通过 HTTP 调用服务的 /inspect 与 /clean 端点，agent 宿主无需 Python。清除分三层——不可见 Unicode/bidi/tag 字符用确定性脚本，统计型文本水印由 agent 重写加可选钩子，文件层清除 C2PA/EXIF/XMP 元数据，支持 PNG/JPEG/PDF/DOCX/MP4 等多种格式。安装器支持 Claude Code、Codex、Cursor、Cowork 等宿主；另有 PostToolUse 钩子对 agent 写入的文件做检查或就地清除。限制：钩子无法改写聊天消息，文本水印清除是 best-effort。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.1 天,年发版 9,53 位贡献者
- 涨星:近 1 天 **+94**(自 20261016 起算)
- 安装:pypi 包 `pytest` 月下载 761,970,029
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / OLLAMA

## 能力要点

- 三层清除：Unicode/bidi 确定性脚本、统计文本水印、C2PA/EXIF/XMP 文件元数据
- 技能为 HTTP 薄客户端，服务仅依赖 Python 3.10+ 标准库
- PostToolUse 钩子对 agent 写入文件自动检查或就地清除（check/clean 两种模式）
- 支持 Claude Code/Codex/Cursor/Cowork 等多个宿主的安装与插件市场

## 适用场景

- 清除自己生成的 AI 文本与文件中的隐性水印与来源标记
- 通过 pre-commit 或 CI SARIF 导出检查入库内容的标记
- 在 Claude Code 中用钩子自动清理 agent 写出的文件

## 场景标签

 · 领域:内容溯源与隐私工具

## 证据(README 行号)

> L14: Agent skill + stdlib Python service to strip **multi-vendor AI provenance marks** from text and files — for privacy
> L16: |Layer|Target|How|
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `4bf7116ee892` · [字段定义](../../DATASET.md)*
