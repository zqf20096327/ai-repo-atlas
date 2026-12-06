# MicroZ-LLC/AllInOneIME

⭐ 72 · Swift · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/MicroZ-LLC/AllInOneIME) · [官网](https://allinoneime.com) · 组织维护 · 中文 README

**macOS 输入法：任意输入框内用 @ 命令调用 AI 改写/翻译/问答**

一款 macOS 系统输入法（要求 macOS 14+，Apple silicon 与 Intel 均可），在任意应用的文本框内以 @ 前缀触发命令：@improve 润色、@translate 翻译、@question 问答（最多 5 轮对话）、@agent 交给 Claude Code 等编码代理、@open 查找文件；用户使用自己的 AI provider 与 API key。同时是完整的拼音输入法（基于 Rime 与 rime-ice），另支持法语、韩语、印地文输入、剪贴板历史、自定义脚本命令，可通过 Extensions 扩展。许可为 FSL-1.1-ALv2，经 Apple 公证，从 GitHub Releases 下载。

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

- 任意文本框内 @ 命令调用 AI：润色、翻译、问答、回复、交给编码代理
- 内置基于 Rime 与 rime-ice 的完整拼音输入法，另支持法/韩/印地文
- 魔法键可改为 #、% 等符号，支持自定义脚本作为命令
- 经 Apple Developer ID 签名与公证

## 适用场景

- 写邮件或消息时直接在输入框内润色与翻译
- 不切换应用就向 AI 提问并把答案插入文本
- 用拼音输入法的同时获得 AI 命令能力

## 场景标签

`AI 助手` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L31: A macOS input method with AI commands in every text field. Start a sentence with `@` and press ⏎ when done:
> L35: and the list says what can be done with it, the likeliest first (One @). Without `@`, your keys go to the app as us
> L36: (pinyin, built on Rime and rime-ice), French, Korean (Hangul) and Hindi (Devanagari from Latin letters), and runs

## 星数曲线

```mermaid
xychart-beta
    title "MicroZ-LLC/AllInOneIME 星数(近 16 点)"
    x-axis ["2026-11-06", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 5 --> 78
    line [11, 13, 14, 15, 16, 17, 19, 20, 40, 51, 52, 59, 65, 68, 72, 72]
```

2026-11-06 11 → 2026-12-06 72（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `60f500f89e70` · [字段定义](../../DATASET.md)*
