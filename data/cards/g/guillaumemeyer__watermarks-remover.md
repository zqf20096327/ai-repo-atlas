# guillaumemeyer/watermarks-remover

⭐ 29,799 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/guillaumemeyer/watermarks-remover) · [官网](https://github.com/guillaumemeyer/watermarks-remover) · 个人维护

**为自有内容清除多厂商 AI 溯源水印的 agent 技能与本地服务**

由 agent skill 与纯 stdlib Python HTTP 服务两部分组成：skill 是薄客户端，通过 HTTP 调用服务，agent 宿主无需 Python。清理分三层——确定性脚本处理不可见 Unicode/bidi/tag 字符，agent 改写处理统计型文本水印，文件层剥离 C2PA/EXIF/XMP/文档属性，覆盖 PNG 到 MP4 等多种格式。支持 Claude Code 插件市场安装、PostToolUse hook 对 agent 写入文件做确定性检查/清理，并提供 pre-commit 门禁与 CI SARIF 导出。限制：hook 无法过滤聊天消息中的文本。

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

- 三层清理：确定性脚本、agent 改写、文件元数据剥离（C2PA/EXIF/XMP）
- 多宿主安装目标：Claude Code、Codex、Cursor、Cowork、Grok
- PostToolUse hook 对 agent 写入文件执行确定性 check/clean 两种模式
- 服务仅依赖 Python 3.10+ stdlib，无第三方依赖

## 适用场景

- 清理自己生成的 AI 文本中的不可见水印字符
- 剥离自有图片/文档中的 C2PA 与 EXIF 元数据
- 让 Claude Code 在写文件时自动检查并按需清理溯源标记
- 在 git 提交前通过 pre-commit 门禁拦截带水印的文件

## 场景标签

 · 领域:AI 生态工具/内容溯源与隐私

## 证据(README 行号)

> L14: Agent skill + stdlib Python service to strip **multi-vendor AI provenance marks** from text and files — for privacy
> L16: |Layer|Target|How|
> L22: Vendors / ecosystems (class-level): **Claude**, **Gemini / SynthID-Text**, **Mistral / Keyrings + TextOrca**, **Ope

## 星数曲线

```mermaid
xychart-beta
    title "guillaumemeyer/watermarks-remover 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 24298 --> 30299
    line [24798, 26710, 26998, 27134, 27260, 27354, 27419, 27488, 27614, 27687, 27764, 27840, 27894, 28030, 28139, 28258, 28670, 28861, 28977, 29068, 29180, 29306, 29456, 29566, 29695, 29744, 29799]
```

2026-11-07 24,798 → 2026-12-07 29,799（+5,001）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `91deb01332af` · [字段定义](../../DATASET.md)*
