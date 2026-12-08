# earheart-hq/earheart

⭐ 35 · JavaScript · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/earheart-hq/earheart) · [官网](https://github.com/earheart-hq/earheart/releases/latest) · 组织维护

**给编程 agent 的本地语音听写工具：热键说话直接粘贴**

一款桌面听写应用（Electron，macOS/Linux/Windows）：按全局热键说话，语音在本机由 NVIDIA Parakeet 转写，再用 Granite 4.0 Micro 清理口头语、假开头与回退表述，粘贴到当前聚焦的应用——终端里的 Claude Code、Codex CLI、Cursor 聊天框或任意文本框。模型在应用内进程运行，无 Python、无账号、无遥测；也可改用自建或托管 API。面向与编程 agent 长提示词交互的开发者，兼作通用听写。当前只粘贴不提交，agent 不能语音回话。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 端到端本地运行：Parakeet 转写 + Granite 4.0 Micro 清理均在设备上，音频与文本不外传
- 粘贴到任意聚焦窗口，无需集成、插件或 API key
- 技术词典、Always replace 规则与口语片段（snippets）支持
- 提供 Stream Deck 插件、语音命令、按目的地格式化等扩展功能

## 适用场景

- 对着终端里的 Claude Code/Codex 口述长提示词，免去打字
- 向 Cursor/VS Code 聊天框口述需求并自行回车提交
- 在邮件、笔记、GitHub issue 等任意文本框做通用听写

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L43: Earheart turns that part into talking. Press a global hotkey, say what you
> L44: want, press it again: your speech is transcribed on-device (NVIDIA Parakeet),
> L50: **Your voice and transcripts stay on your machine**, which matters more for agent prompts than for

## 星数曲线

```mermaid
xychart-beta
    title "earheart-hq/earheart 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-08"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-30 34 → 2026-12-08 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `4717241a608f` · [字段定义](../../DATASET.md)*
