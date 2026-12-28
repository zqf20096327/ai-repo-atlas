# earheart-hq/earheart

⭐ 35 · JavaScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/earheart-hq/earheart) · [官网](https://github.com/earheart-hq/earheart/releases/latest) · 组织维护

**给开发者用语音向 Claude Code/Codex/Cursor 输入提示词的本地听写工具**

面向与编码代理协作的开发者的桌面听写工具：按全局热键说话，语音在本机完成转写（NVIDIA Parakeet）与清理（Granite 4.0 Micro 去除填充词与口误），随后粘贴到当前获得焦点的应用——终端里的 Claude Code、Codex、Cursor 聊天框或任意文本框。两个模型默认在应用内进程运行，无需 Python、账号或遥测；也可改用自建服务器或 OpenAI 兼容 API。附带技术名词词典、固定替换规则、语音片段、按目标格式化与 Stream Deck 集成。提供 Windows/macOS/Linux 版本，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全局热键语音输入，转写与清理均在本机完成，音频与文本不出机器
- 粘贴到任意获焦应用，无需 API key、插件或账号集成
- 技术词典与 Always replace 规则纠正 pnpm/kubectl 等专有名词拼写
- 提供 Clean/Verbatim/Polished 三种清理风格及暂停续录、语音命令等功能

## 适用场景

- 在终端里对 Claude Code/Codex 口述长提示词，免去大量打字
- 把当天的代码上下文、约束条件口述给任意编码代理
- 在邮件、笔记、issue 等任意文本框中做通用听写

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L44: Earheart turns that part into talking. Press a global hotkey, say what you
> L45: want, press it again: your speech is transcribed on-device (NVIDIA Parakeet),
> L46: tidied up on-device (Granite 4.0 Micro drops the *ums*, false starts and
> L54: **inside the app, on your computer** — no separate program, no Python, no

## 星数曲线

```mermaid
xychart-beta
    title "earheart-hq/earheart 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-28"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-30 34 → 2026-12-28 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c0c028713e1a` · [字段定义](../../DATASET.md)*
