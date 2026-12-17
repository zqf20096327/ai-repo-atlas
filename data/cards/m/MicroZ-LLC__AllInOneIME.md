# MicroZ-LLC/AllInOneIME

⭐ 90 · Swift · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/MicroZ-LLC/AllInOneIME) · [官网](https://allinoneime.com) · 组织维护 · 中文 README

**在任意文本框内调用 AI 的 macOS 输入法，兼带拼音输入**

macOS 系统输入法：在任意应用的文本框中以 `@` 触发命令，`@improve` 润色文字并给出改写、`@translate` 翻译、`@question` 问答并支持多轮追问、`@agent` 交接给已安装的编码 agent（Claude Code、Gemini CLI 等）、`@open` 查找文件与应用。命令词可自定义，可运行用户脚本；使用用户自己的 AI provider 与密钥。不带 `@` 时是常规输入，同时内置基于 Rime/rime-ice 的拼音输入及法语、韩语、印地文输入。提供 GitHub Releases 下载，需 macOS 14+，支持 Apple silicon 与 Intel。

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

- 任意文本框内 `@` 触发润色/翻译/问答/文件查找等命令
- `@agent` 将任务交接给 Claude Code、Gemini CLI 等编码 agent
- 内置基于 Rime 与 rime-ice 的拼音输入，另支持法语、韩语、印地文
- 使用用户自己的 AI provider 与密钥，魔法键可自定义

## 适用场景

- 在任意应用里直接润色或翻译正在写的文字
- 不打断当前输入流程地向 AI 提问并插入答案
- 用拼音输入中文同时获得 AI 命令能力

## 场景标签

`AI 助手` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L40: A macOS input method with AI commands in every text field. Start a sentence with `@` and press ⏎ when done:
> L44: and the list says what can be done with it, the likeliest first (One @). Without `@`, your keys go to the app as us
> L45: (pinyin, built on Rime and rime-ice), French, Korean (Hangul) and Hindi (Devanagari from Latin letters), and runs

## 星数曲线

```mermaid
xychart-beta
    title "MicroZ-LLC/AllInOneIME 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 9 --> 94
    line [16, 17, 19, 20, 40, 51, 52, 59, 65, 68, 72, 74, 76, 82, 83, 84, 87, 87]
```

2026-11-18 16 → 2026-12-17 87（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `2207ffe87b80` · [字段定义](../../DATASET.md)*
