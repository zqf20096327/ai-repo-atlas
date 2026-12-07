# MicroZ-LLC/AllInOneIME

⭐ 72 · Swift · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/MicroZ-LLC/AllInOneIME) · [官网](https://allinoneime.com) · 组织维护 · 中文 README

**macOS 输入法：任意文本框中 @ 触发 AI 润色/翻译/问答与完整拼音输入**

一款 macOS 输入法（macOS 14+，支持 Apple silicon 与 Intel），核心机制是任意应用任意文本框中以魔法键（默认 @）触发命令：@improve 润色改写、@translate 翻译、@question 提问、@agent 交给 Claude Code 等编码代理、@open 打开文件/应用/网址；同时是基于 Rime 与 rime-ice 的完整拼音输入法，另支持法语、韩语、印地语输入，可自定义脚本命令。AI 使用用户自己的 provider 与 API key。以 GitHub Releases 分发，经 Apple 公证，许可证为 FSL-1.1-ALv2。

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

- 任意文本框内 @ 触发 AI 命令：润色、翻译、提问、移交编码代理
- 内置基于 Rime/rime-ice 的完整拼音输入法，另支持法/韩/印地语
- 魔法键可自定义（#/%/& 等），支持自建脚本命令扩展
- 剪贴板历史（⌃V）与 iCloud 学习词同步

## 适用场景

- 写邮件/文档时随手让 AI 润色或翻译一段话
- 在任意应用里直接向 AI 提问并把答案插入文本框
- 需要拼音输入法的同时获得 AI 命令能力

## 场景标签

`AI 助手` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L40: A macOS input method with AI commands in every text field. Start a sentence with `@` and press ⏎ when done:
> L44: and the list says what can be done with it, the likeliest first (One @). Without `@`, your keys go to the app as us
> L45: (pinyin, built on Rime and rime-ice), French, Korean (Hangul) and Hindi (Devanagari from Latin letters), and runs

## 星数曲线

```mermaid
xychart-beta
    title "MicroZ-LLC/AllInOneIME 星数(近 16 点)"
    x-axis ["2026-11-07", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 5 --> 78
    line [11, 13, 14, 15, 16, 17, 19, 20, 40, 51, 52, 59, 65, 68, 72, 72]
```

2026-11-07 11 → 2026-12-07 72（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `fdb96bd1bd20` · [字段定义](../../DATASET.md)*
