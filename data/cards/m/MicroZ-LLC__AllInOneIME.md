# MicroZ-LLC/AllInOneIME

⭐ 91 · Swift · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/MicroZ-LLC/AllInOneIME) · [官网](https://allinoneime.com) · 组织维护 · 中文 README

**在任意输入框调用 AI 的 macOS 输入法，兼全功能拼音输入**

macOS 输入法（macOS 14+，Apple silicon 与 Intel），核心机制是在任意应用的文本框中用魔法键（默认 @）触发命令：@improve 润色文本、@translate 翻译、@question 问答、@agent 把内容交给 Claude Code 等编码 agent、@open 查找文件与应用。使用用户自己的 AI provider 与 API key。不带 @ 时是常规输入法，内置基于 Rime 与 rime-ice 的拼音，另支持法文、韩文、印地文输入，并支持剪贴板历史、自定义脚本命令。许可为 FSL-1.1-ALv2，安装包经 Apple 公证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意文本框内 @ 前缀触发 AI 命令（润色/翻译/问答）
- @agent 可将内容转交 Claude Code、Gemini CLI 等编码 agent
- 基于 Rime 与 rime-ice 的拼音输入，另支持法/韩/印地文
- 剪贴板历史、脚本扩展与可配置魔法键

## 适用场景

- 在任何应用里选中文本后直接润色或翻译
- 输入框内直接向 AI 提问并获得答案
- 中文拼音输入并顺带使用 AI 命令
- 把草稿一键交给编码 agent 处理

## 场景标签

`AI 助手` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L40: A macOS input method with AI commands in every text field. Start a sentence with `@` and press ⏎ when done:
> L44: and the list says what can be done with it, the likeliest first (One @). Without `@`, your keys go to the app as us
> L45: (pinyin, built on Rime and rime-ice), French, Korean (Hangul) and Hindi (Devanagari from Latin letters), and runs

## 星数曲线

```mermaid
xychart-beta
    title "MicroZ-LLC/AllInOneIME 星数(近 19 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-23"]
    y-axis "stars" 10 --> 98
    line [17, 19, 20, 40, 51, 52, 59, 65, 68, 72, 74, 76, 82, 83, 84, 87, 90, 91, 91]
```

2026-11-24 17 → 2026-12-23 91（+74）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `960c98308b7f` · [字段定义](../../DATASET.md)*
