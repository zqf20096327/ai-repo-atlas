# PhilipSchmid/textwarden

⭐ 54 · Swift · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/PhilipSchmid/textwarden) · [官网](https://textwarden.io) · 个人维护

**macOS 全系统离线语法检查器：本机实时拼写与风格建议**

面向 macOS 用户的免费开源语法检查与写作辅助工具，实时检查英语拼写、语法、标点与风格。默认使用内置 Harper 引擎完全离线运行，可选配置本地 LanguageTool 服务器实现多语言检查；可选 AI 功能（改写、按风格重写、AI Compose 起草）调用 Apple Intelligence 在设备上运行。通过 Accessibility 权限读取并修改各应用的文本框，提供浏览器扩展覆盖 Chrome/Firefox/Safari 等，支持应用级暂停、自定义词典与可读性评分。仅提供 macOS 版本，无 Windows/Linux/iOS/Android。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 默认离线：Harper 引擎本地检查，无账户、无遥测、无订阅
- 可选本地 LanguageTool 服务器支持多语言校对
- Apple Intelligence 本机 AI 改写与 AI Compose（默认关闭，需 M 系列芯片）
- 浏览器扩展与 30+ 应用支持列表，含按应用暂停控制

## 适用场景

- 在 Mail/微信/Slack 等应用中输入时实时获得拼写和语法修正
- 离线环境下对英文写作做校对和风格改写
- 本地 LanguageTool 服务器上校对多语言文档

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L8: TextWarden is a free, open-source grammar checker and writing assistant for macOS. It checks English spelling, gramm
> L23: - **On-device proofreading:** Choose the bundled Harper engine or a local LanguageTool server in **Preferences → Gr
> L59: These features are off by default. Grammar checking, spell checking, custom dictionaries, language detection, and r

## 星数曲线

```mermaid
xychart-beta
    title "PhilipSchmid/textwarden 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-22", "2026-11-23", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 39 --> 55
    line [40, 45, 46, 47, 48, 49, 50, 52, 54, 54]
```

2026-11-07 40 → 2026-12-07 54（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `11356ca36bbc` · [字段定义](../../DATASET.md)*
