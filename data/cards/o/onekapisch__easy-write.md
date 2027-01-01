# onekapisch/easy-write

⭐ 39 · Swift · MIT · 推送 2026-12-13 · [GitHub](https://github.com/onekapisch/easy-write) · [官网](https://www.onekapisch.com/products/easy-write/) · 个人维护

**Mac 菜单栏应用：快捷键原地翻译改写选中文字，全程本地**

面向在非母语下写邮件、消息、文档的 Mac 用户：通过辅助功能 API 读取任意应用中的选中文本，按快捷键触发翻译或改写并原位替换，支持德/法/西等语言的尊称区分（Sie/du）、自定义动作（修语法、缩写、礼貌回复）和术语表。底层使用 macOS 26 内置的 Apple Intelligence 端侧模型，无需账户、API key 或云服务。需 Apple Silicon 与 macOS 26+，提供 DMG 安装包、Homebrew Cask 和源码构建三种途径；依赖目标应用通过辅助功能暴露选中文本。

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

- 选中文本按快捷键原地替换为译文/改写结果，覆盖支持辅助功能的应用
- Screen Translate 截屏识别不可选中文本（字幕、图片、扫描 PDF），端侧文字识别
- 13 种语言与正式/非正式语气区分，支持自定义动作与按应用记忆设置
- 纯端侧运行，无账户、无 API key、无遥测，历史默认关闭

## 适用场景

- 写德语/法语邮件时按快捷键把选中文本换成正确敬称语气的译文
- 翻译视频字幕或扫描 PDF 上的不可选中文字
- 一键修复语法、缩短句子或生成礼貌回复
- 需要隐私保证的本地翻译，不向云端发送任何文本

## 场景标签

`OCR` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: Select text in apps that expose it through macOS Accessibility, press a shortcut, and it's **replaced in place** wit
> L9: grammar, make it shorter, reply politely. Powered entirely by Apple's **on-device** model (Apple
> L10: Intelligence). **No accounts. No API keys. No cloud.** Your text never leaves your Mac.

## 星数曲线

```mermaid
xychart-beta
    title "onekapisch/easy-write 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-14", "2026-12-30", "2027-01-01"]
    y-axis "stars" 35 --> 40
    line [36, 38, 39, 39]
```

2026-12-03 36 → 2027-01-01 39（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `63c76cef157b` · [字段定义](../../DATASET.md)*
