# guillaumemeyer/watermarks-remover

⭐ 31,571 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/guillaumemeyer/watermarks-remover) · 个人维护

**为 agent 主机提供清除自有内容中 AI 水印/溯源标记的技能与服务**

由两部分组成：一个 agent skill（纯 markdown，经 HTTP 调用后端）和一个仅用 Python 3.10+ 标准库的本地 HTTP 服务。清除分三层：A 层用确定性脚本处理不可见 Unicode/双向字符等；B 层针对统计型文本水印，借助 agent 改写及可选 rewrite_text.py 钩子；文件层剥离 C2PA/EXIF/XMP/文档属性，覆盖 PNG/PDF/DOCX/MP4 等格式。适用于用户自有的内容，定位是隐私与卫生用途。安装方式包括 Claude Code 插件市场、install_skill.py 脚本（目标含 Codex/Cursor/Cowork/Grok），并注册 PostToolUse 钩子实现写入文件的确定性检查或就地清理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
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

- 三层清除：不可见 Unicode（确定性脚本）、统计型文本水印（agent 改写）、C2PA/EXIF/XMP 元数据
- PostToolUse 钩子对 agent 写入的文件做 check/clean 两种模式处理
- skill 为纯 HTTP 薄客户端，服务端仅依赖 Python 3.10+ 标准库
- 覆盖 Claude、Gemini/SynthID-Text、Mistral、OpenAI、open-LLM 绿表/Keyed-Gumbel 等类别的标记

## 适用场景

- 清除自己生成内容中的 AI 溯源水印（隐私用途）
- 在 Claude Code/Codex/Cursor 中自动检查并清理 agent 写出文件的元数据
- 发布前剥离文档与图片中的 C2PA/EXIF 标记

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L14: Agent skill + stdlib Python service to strip **multi-vendor AI provenance marks** from text and files — for privacy
> L34: In Claude Code, the fastest route is the bundled

## 星数曲线

```mermaid
xychart-beta
    title "guillaumemeyer/watermarks-remover 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 29245 --> 31782
    line [29456, 29566, 29695, 29744, 29799, 29898, 30108, 30192, 30270, 30348, 30445, 30560, 30628, 30733, 30789, 30837, 30911, 30996, 31049, 31085, 31132, 31166, 31271, 31323, 31439, 31502, 31571]
```

2026-12-03 29,456 → 2027-01-01 31,571（+2,115）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `e8c5fde2c8bd` · [字段定义](../../DATASET.md)*
