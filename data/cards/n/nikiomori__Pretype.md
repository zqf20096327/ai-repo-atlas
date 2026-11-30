# nikiomori/Pretype

⭐ 53 · Swift · MIT · 推送 2026-11-22 · [GitHub](https://github.com/nikiomori/Pretype) · [官网](https://pretype.app) · 个人维护

**macOS 全系统本地离线 AI 输入自动补全工具**

运行于菜单栏的 macOS 应用，在任何文本框的光标处给出本地模型生成的补全建议，Tab 逐词接受、⇧Tab 全部接受；另提供拼写修正、整行改写、按屏幕对话生成回复草稿、按键式听写与语音指令。默认文本留在本机，不需账号或 API key；可选接入托管 API 提供商。要求 macOS 26+ 与 Apple Silicon（M1 起），8GB 内存可用，默认模型下载约 1.5–5.3 GB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 系统级全文本框补全，本地模型生成，建议延迟 17–81 ms
- 拼写修正药丸、整行改写（词级 diff 预览）、回复草稿生成
- 按键与免持听写，使用 macOS 语音模型或 Parakeet（约 610 MB）
- 可按应用/网站关闭，支持按内存档位自动选模型与 Words 纯词典模式

## 适用场景

- 邮件、聊天、笔记等所有文本框获得自动补全
- 本地离线修正拼写与改写句子
- 按屏幕对话生成下一封回复草稿
- 离线听写并自动加标点与人名术语还原

## 场景标签

`AI 写作` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L5: **System-wide AI autocomplete for macOS.**
> L6: Pretype shows a suggestion at the caret in each text field. A local model makes it. Your text stays on your Mac, unl
> L75: |**Hosted models** *(optional, off)*|OpenAI, Anthropic, Google Gemini, Groq, Mistral, OpenRouter, DeepSeek, or a lo

## 星数曲线

```mermaid
xychart-beta
    title "nikiomori/Pretype 星数(近 13 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-18", "2026-11-23", "2026-11-27", "2026-11-30"]
    y-axis "stars" 33 --> 54
    line [36, 38, 40, 42, 44, 45, 34, 48, 50, 51, 52, 53, 53]
```

2026-10-28 36 → 2026-11-30 53（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `d19a5f2360a8` · [字段定义](../../DATASET.md)*
