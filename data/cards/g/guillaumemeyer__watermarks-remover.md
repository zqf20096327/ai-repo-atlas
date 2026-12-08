# guillaumemeyer/watermarks-remover

⭐ 29,898 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/guillaumemeyer/watermarks-remover) · 个人维护

**剥离自有内容中多厂商 AI 水印/溯源标记的 Agent 技能与本地服务**

由 agent skill 与 stdlib Python HTTP 服务两层组成，清除用户自有文本与文件中的多厂商 AI 溯源标记：Layer A 用确定性 Python 脚本处理不可见 Unicode、bidi、tag 字符；Layer B 借助 agent 重写处理统计型文本水印；文件层清理 C2PA/EXIF/XMP 等元数据，支持 PNG/PDF/DOCX/MP4 等多种格式。技能是纯 markdown 薄客户端，通过 HTTP 调用服务，宿主无需 Python；提供 Claude Code 插件市场、多 agent 宿主安装器及 PostToolUse hook 自动清理。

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

- 三层清理：不可见字符（确定性脚本）、统计文本水印（agent 重写）、文件元数据（C2PA/EXIF/XMP）
- 支持 Claude Code、Codex、Cursor、Grok、Cowork 等多个 agent 宿主的技能安装
- PostToolUse hook 在 agent 写文件时自动检测/清理（check/clean 两种模式）
- 核心服务仅依赖 Python 3.10+ 标准库，无第三方依赖

## 适用场景

- 清理自己生成文档中的不可见 AI 溯源字符
- 在 git 提交前用 pre-commit 门禁检查文件水印
- 为 claude.ai/Cowork 会话上传打包好的清理技能

## 场景标签

 · 领域:内容工具/隐私

## 证据(README 行号)

> L14: Agent skill + stdlib Python service to strip **multi-vendor AI provenance marks** from text and files — for privacy
> L18: |**A**|Invisible Unicode, exotic spaces, bidi, tag chars|Deterministic Python scripts|
> L26: Skill path: `skills/remove-ai-marks/`
> L27: Service path: `service/`

## 星数曲线

```mermaid
xychart-beta
    title "guillaumemeyer/watermarks-remover 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 26402 --> 30107
    line [26710, 26998, 27134, 27260, 27354, 27419, 27488, 27614, 27687, 27764, 27840, 27894, 28030, 28139, 28258, 28670, 28861, 28977, 29068, 29180, 29306, 29456, 29566, 29695, 29744, 29799, 29799]
```

2026-11-08 26,710 → 2026-12-08 29,799（+3,089）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `aee13532541a` · [字段定义](../../DATASET.md)*
