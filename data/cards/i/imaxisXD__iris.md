# imaxisXD/iris

⭐ 118 · Rust · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/imaxisXD/iris) · [官网](https://iris.imabhishek.fyi/) · 个人维护

**Mac/Windows 离线本地 AI 语法检查与语气改写工具**

一款运行在本地设备上的桌面工具，用户在任意文本框按快捷键即可对聊天、邮件、笔记中的文本做语法修正或语气改写，通过系统辅助功能读取文本框内容并回填修改结果。基于自训练模型（Mac 用 MLX、Windows 用 GGUF），模型首次使用时从 Hugging Face 下载，之后完全离线运行，文本不上传服务器。提供 Fix、Quick Fix、四种内置语气及自定义语气、不改写词表等功能。限制：仅支持英语（Hindi/Hinglish 会翻译为英语），单次约 1000 词。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地运行模型，无账户、无云端、无跟踪，下载模型后可离线使用
- 通过系统辅助功能在任意文本框内读取并回填修改，无需插件
- Fix/Quick Fix 两种模式，内置 Professional/Friendly/Shorter/Clearer 语气，支持自定义语气
- @mentions、代码、专有名词等在模型处理前被摘出、处理后还原

## 适用场景

- 聊天和邮件输入时实时修正语法并保留个人语气
- 离线环境下对敏感文本做语法检查
- 将 Hindi/Hinglish 输入转为英语并对照显示

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L19: - **Private by design.** The model runs on your computer. Your text is never sent anywhere: no account, no cloud, n
> L3: **Iris fixes your grammar and changes your tone right where you write: chat, email, notes, your browser.** Press its
> L22: - **Trained for the job.** Iris's own models learned Fix and the tones from about 10,000 examples.

## 星数曲线

```mermaid
xychart-beta
    title "imaxisXD/iris 星数(近 13 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 129
    line [3, 34, 47, 65, 69, 75, 87, 96, 103, 109, 113, 115, 118]
```

2026-12-14 3 → 2026-12-27 118（+115）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6a443c0f65d6` · [字段定义](../../DATASET.md)*
