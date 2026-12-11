# guillaumemeyer/watermarks-remover

⭐ 30,108 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/guillaumemeyer/watermarks-remover) · 个人维护

**供 AI agent 调用的技能与服务，清除自有内容的 AI 水印**

提供 agent skill 与纯标准库 Python HTTP 服务两部分：Layer A 用确定性脚本清除不可见 Unicode、双向字符、tag 字符；Layer B 通过 agent 改写处理统计型文本水印；文件层清除 C2PA/EXIF/XMP/文档属性，覆盖 PNG、PDF、DOCX、MP4 等格式。技能是 HTTP 薄客户端，安装到 Claude Code、Codex、Cursor、Grok 等 host，支持插件市场安装与 PostToolUse hook 自动检查/清理。局限：聊天消息本身无法在发送前过滤，文本清理依赖模型指令属尽力而为。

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

- 三层清除机制：确定性脚本、agent 改写、文件元数据剥离
- 支持 C2PA/EXIF/XMP 与 20 余种文件格式
- PostToolUse hook 提供 check/clean 两种确定性模式
- skill 为 HTTP 薄客户端，agent host 无需 Python

## 适用场景

- 清除自己生成文档中的不可见水印与 C2PA 元数据
- 在 Claude Code 中通过 hook 自动检查 agent 写出的文件
- 为 claude.ai/Cowork 云会话上传清洁技能包

## 场景标签

 · 领域:隐私/内容处理工具

## 证据(README 行号)

> L14: Agent skill + stdlib Python service to strip **multi-vendor AI provenance marks** from text and files — for privacy
> L17: |---|---|---|

## 星数曲线

```mermaid
xychart-beta
    title "guillaumemeyer/watermarks-remover 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 26976 --> 30392
    line [27260, 27354, 27419, 27488, 27614, 27687, 27764, 27840, 27894, 28030, 28139, 28258, 28670, 28861, 28977, 29068, 29180, 29306, 29456, 29566, 29695, 29744, 29799, 29898, 30108, 30108]
```

2026-11-12 27,260 → 2026-12-11 30,108（+2,848）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 low · 依据 README sha `ff1ca8c15fb0` · [字段定义](../../DATASET.md)*
