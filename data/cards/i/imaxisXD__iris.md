# imaxisXD/iris

⭐ 109 · Rust · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/imaxisXD/iris) · [官网](https://iris.imabhishek.fyi/) · 个人维护

**面向 Mac 用户的 100% 离线本地语法检查与语气改写工具**

一款常驻 macOS 菜单栏的语法修正与语气改写应用：在任意应用的文本框按快捷键即可调用，文本全部在本地由 MLX 运行的模型处理，无账号、无云端请求（模型首次从 Hugging Face 下载除外）。内置 Fix 模式与 Professional/Friendly/Shorter 等语气，支持自定义语气与个人风格；@提及、链接、代码等元素以占位符保护后再送入模型。限制：面向英语设计，其他语言被翻译为英语而非修正；模型基于 Gemma 训练，需遵守 Gemma 条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意应用文本框内快捷键调用，文本不离开本机
- Fix 模式只改语法拼写，保留原句风格；受保护词列表可防止模型改动专有名词
- Professional/Friendly/Shorter/Clearer 内置语气，支持自定义语气与个人风格
- 使用 Apple MLX 在 Apple Silicon 上本地推理，典型修正约 0.3 秒

## 适用场景

- 在 Slack/Mail 等应用里写完消息后快速修语法
- 把草稿改写成专业或更简短的语气再发送
- 隐私敏感环境下需要完全不联网的写作辅助
- Hinglish 等混合语言写作用翻译修正为英语

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **Iris fixes your grammar and changes your tone in any app on your Mac: Slack, Mail, Notes, your browser.** Press ⌃ 
> L11: - **Private by design.** The model runs on your Mac with Apple's MLX. Your text is never sent anywhere: no account,
> L126: - Iris's models are trained from Google's Gemma 4, under the Gemma Terms of Use. Read them before rolling Iris out

## 星数曲线

```mermaid
xychart-beta
    title "imaxisXD/iris 星数(近 10 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 119
    line [3, 34, 47, 65, 69, 75, 87, 96, 103, 109]
```

2026-12-14 3 → 2026-12-24 109（+106）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `35972f74641d` · [字段定义](../../DATASET.md)*
