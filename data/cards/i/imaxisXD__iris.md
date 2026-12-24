# imaxisXD/iris

⭐ 113 · Rust · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/imaxisXD/iris) · [官网](https://iris.imabhishek.fyi/) · 个人维护

**Mac/Windows 菜单栏本地离线语法检查与语气改写工具**

Iris 是一款开源桌面应用，通过系统辅助功能读取当前文本框，用本地运行的模型修正语法、拼写并按 Professional/Friendly/Shorter/Clearer 等语气改写，替换前逐处标注差异，支持撤销与 Quick Fix 快捷键。模型完全本地推理（Mac 用 MLX，Windows 用 GGUF），文本不上传服务器；@提及、链接、代码、用户词表等内容在推理前摘出并回填。提供三档模型按内存选择，模型从 Hugging Face 下载一次后可离线使用。限制：仅支持英文（印地语/Hinglish 先翻译），单次约 1000 词。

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

- 全局热键读取任意文本框，标注差异后确认替换或 Quick Fix 直接改写
- 本地模型推理（Mac MLX / Windows GGUF），无账号、无云端、可离线运行
- 受保护词表与 @提及、链接、代码等在模型处理前摘出并回填
- 三档模型（Best quality/Fast/Tiny）按内存选择，可存放在外部驱动器

## 适用场景

- 在聊天、邮件、笔记输入框里直接修正语法而不离开原应用
- 不联网环境下处理敏感文本的语法与语气改写
- 把印地语或 Hinglish 输入转成英文
- 为不同应用设置不同默认语气和个人风格规则

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L19: - **Private by design.** The model runs on your computer. Your text is never sent anywhere: no account, no cloud, n
> L3: **Iris fixes your grammar and changes your tone right where you write: chat, email, notes, your browser.** Press its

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b35b94545097` · [字段定义](../../DATASET.md)*
