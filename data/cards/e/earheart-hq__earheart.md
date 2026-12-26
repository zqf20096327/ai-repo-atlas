# earheart-hq/earheart

⭐ 35 · JavaScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/earheart-hq/earheart) · [官网](https://github.com/earheart-hq/earheart/releases/latest) · 个人维护

**按热键语音输入编码 agent 提示词的本地听写工具**

面向使用编码 agent 的开发者：按全局热键说话，语音在本机由 Parakeet 转录、由 Granite 4.0 Micro 清理（去除口头语与假起头），然后粘贴到当前获得焦点的应用（终端里的 Claude Code、Codex、Cursor 聊天框等）。两个模型默认在应用内进程运行，无需 Python、账号或遥测；也支持配置 OpenAI 兼容 API 或自有服务。提供清理风格（Clean/Verbatim/Polished）、技术词典、替换规则、口述片段、按目标格式化等功能，支持 macOS、Linux、Windows。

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

- 全局热键听写，转写与清理均在本机完成，音频与文本不出本机
- 粘贴到当前焦点窗口，无需集成、插件、API key 或账号
- 技术词典与 Always replace 规则纠正专业术语拼写
- 支持口述片段、按目标的格式化、语音命令与 Stream Deck 控制

## 适用场景

- 向终端里的 Claude Code / Codex 口述长提示词而不用打字
- 在 Cursor 或 VS Code 聊天框中语音输入
- 在邮件、issue、笔记等任意文本框做通用听写

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L44: Earheart turns that part into talking. Press a global hotkey, say what you
> L45: want, press it again: your speech is transcribed on-device (NVIDIA Parakeet),
> L53: layout, your architecture, your unshipped work. Out of the box both models run

## 星数曲线

```mermaid
xychart-beta
    title "earheart-hq/earheart 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-26"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-30 34 → 2026-12-26 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `caf5ddfd3512` · [字段定义](../../DATASET.md)*
