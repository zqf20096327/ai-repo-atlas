# onekapisch/easy-write

⭐ 36 · Swift · MIT · 推送 2026-11-13 · [GitHub](https://github.com/onekapisch/easy-write) · [官网](https://www.onekapisch.com/products/easy-write/) · 个人维护

**Mac 上免切换应用的原位翻译改写工具，端侧运行无需账号**

面向在非母语环境下写邮件、消息与文档的 Mac 用户：通过快捷键选中并原位替换文本，翻译支持德/法语等正式与非正式语气区分，附带语法修正、缩短、礼貌回复等自定义动作。核心机制是调用 macOS 26 系统内置的 Apple Intelligence 端侧模型，文本不离开本机，无需账号、API key 或额外模型安装。限制：需要 Apple Silicon、macOS 26+ 并开启 Apple Intelligence，目标应用需通过 Accessibility 暴露选中文本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 macOS 内置 Apple Intelligence 端侧模型，无需账号/API key/云端
- 选中文本原位替换，支持正式/非正式语气（Sie vs du、vous vs tu 等）
- 支持 13 种语言及自定义改写动作（语法修正、缩短、keigo 等）
- 可选历史记录默认关闭，禁用即删除本地历史文件

## 适用场景

- 在邮件和即时通讯中用非母语写作时原位翻译并保持正确语气
- 对不可编辑的文本翻译成母语并朗读
- 一键执行语法修正、缩短或礼貌回复等改写动作

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: Select text in apps that expose it through macOS Accessibility, press a shortcut, and it's **replaced in place** wit
> L10: Intelligence). **No accounts. No API keys. No cloud.** Your text never leaves your Mac.
> L108: - **macOS 26 (Tahoe) or later** on **Apple Silicon**

## 星数曲线

```mermaid
xychart-beta
    title "onekapisch/easy-write 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-12-08"]
    y-axis "stars" 32 --> 37
    line [33, 34, 35, 36, 36]
```

2026-11-08 33 → 2026-12-08 36（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `3348f8c671c5` · [字段定义](../../DATASET.md)*
