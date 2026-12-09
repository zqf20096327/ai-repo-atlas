# joshuaeroman/plasmallm

⭐ 31 · QML · GPL-2.0 · 推送 2026-11-08 · [GitHub](https://github.com/joshuaeroman/plasmallm) · 个人维护

**KDE Plasma 6 桌面的 LLM 聊天小组件**

面向 KDE Plasma 6 桌面的系统感知 AI 助手 plasmoid：提供对接多种 LLM 端点的原生桌面聊天界面，集成系统信息采集、网页搜索（DuckDuckGo/SearXNG）与 shell 命令执行（需用户批准）。支持多供应商端点、图片附件、语音输入（OpenAI 兼容转写 API 或本地 Whisper CLI）、Markdown/LaTeX 渲染、上下文压缩，API 密钥经 KWallet 存储。可通过 KDE Store、GitHub Releases 安装，也可从源码构建或运行为独立应用。定位为快速任务与系统工作流，README 自述不替代完整聊天应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对接 Ollama、LM Studio、OpenAI、Anthropic Claude、Gemini 及任意 OpenAI 兼容 API
- 工具调用系统：LLM 可操作文件系统、运行 shell 命令、抓取网页数据（需用户批准）
- 语音输入支持 OpenAI 兼容转写 API 或本地 OpenAI Whisper CLI
- 可运行于面板小组件或独立应用窗口，支持 Flatpak 打包

## 适用场景

- 在 Plasma 桌面侧边栏直接向 LLM 提问技术问题
- 让助手在桌面环境下运行终端命令实现自动化（带批准机制）
- 按住麦克风将语音转写为文字并发送聊天

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: PlasmaLLM is a system-aware AI assistant widget for the KDE Plasma 6 desktop. It provides a native interface to vari
> L15: - **Multi-Provider Support**: Connects to Ollama, LM Studio, OpenAI, Anthropic Claude, Google Gemini, OpenCode Zen/

## 星数曲线

```mermaid
xychart-beta
    title "joshuaeroman/plasmallm 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-11-14", "2026-12-09"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-10 30 → 2026-12-09 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `92a982eedef3` · [字段定义](../../DATASET.md)*
