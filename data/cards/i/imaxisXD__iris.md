# imaxisXD/iris

⭐ 96 · Rust · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/imaxisXD/iris) · [官网](https://iris.imabhishek.fyi/) · 个人维护

**给 Mac 用户的系统级离线语法纠错与语气改写工具**

一个常驻菜单栏的桌面应用：在任意应用的文本框中按快捷键即可对文字做语法修正或语气改写（内置 Professional/Friendly/Shorter/Clearer 等语气，可自定义），修正以编辑标记方式呈现，确认后才替换。模型经 MLX 在本机运行，文本不离开设备；提供保护机制保留 @mention、链接、代码等不被改动，并可设置永不改动的词表与按应用关闭。仅支持 Apple Silicon 与 macOS 15+，面向英语。提供 zip 安装包，也可用 Xcode 与 Rust 从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 系统级快捷键触发，适配 Slack、Mail、浏览器等任意文本框
- MLX 本地推理，无云端、无账号，离线可用
- 占位符保护 @mention/链接/代码/自定义词表不被模型改动
- 支持自定义语气、个人风格与 Hinglish 翻译为英语

## 适用场景

- 在不离开当前应用的情况下修正邮件与聊天消息的语法
- 把随意写的消息一键改成 Professional/Friendly 等语气
- 隐私要求高、文本不能上传云端的工作环境
- Hinglish 等混合语言写作者翻译成英语

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **Iris fixes your grammar and changes your tone in any app on your Mac: Slack, Mail, Notes, your browser.** Press ⌃ 
> L11: - **Private by design.** The model runs on your Mac with Apple's MLX. Your text is never sent anywhere: no account,
> L14: - **Trained for the job.** Iris's own models learned Fix and the tones from thousands of worked examples, so Fix le

## 星数曲线

```mermaid
xychart-beta
    title "imaxisXD/iris 星数(近 8 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 0 --> 105
    line [3, 34, 47, 65, 69, 75, 87, 96]
```

2026-12-14 3 → 2026-12-22 96（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `db453636d0cb` · [字段定义](../../DATASET.md)*
