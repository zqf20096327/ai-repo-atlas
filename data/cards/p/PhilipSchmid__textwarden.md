# PhilipSchmid/textwarden

⭐ 65 · Swift · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/PhilipSchmid/textwarden) · [官网](https://textwarden.io) · 个人维护

**macOS 全系统离线语法检查器，本地保护写作隐私**

面向 macOS 用户的系统级写作辅助应用：默认捆绑 Harper 引擎对英语做实时拼写与语法检查，可选接入本机运行的 LanguageTool 服务器实现多语言校对，另支持 Apple Intelligence、Ollama 或 OpenAI 兼容服务器完成风格改写与 AI 起草。提供浏览器扩展、28 种界面语言、自定义词典与按应用暂停控制。需 macOS 14+ 与辅助功能权限；AI 功能默认关闭，部分功能需 M 系列芯片与 macOS 26。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 默认本地运行：Harper 与本机 LanguageTool 服务器检查语法无需联网
- 支持 Apple Intelligence、Ollama、OpenAI 兼容服务器或 OpenAI/Anthropic/xAI/OpenRouter 付费模型作为改写提供方
- 浏览器扩展覆盖 Chrome/Brave/Vivaldi/Firefox/Zen/Safari
- 69 种语言的排除设置、5 种英语方言与可读性评分

## 适用场景

- 在 Mail、Slack、微信等 Mac 应用中输入时获得实时拼写与语法建议
- 在无网环境下对德语、法语、西语等多语言文本做本地校对
- 选中一段文字按快捷键用指定风格重写，或由提示词起草内容

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L8: TextWarden is a free, open-source writing assistant for macOS. It checks English as you type with bundled Harper. Fo
> L59: These features are off by default. Grammar checking, spell checking, custom dictionaries, language detection, and r

## 星数曲线

```mermaid
xychart-beta
    title "PhilipSchmid/textwarden 星数(近 14 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 46 --> 66
    line [47, 48, 49, 50, 52, 54, 57, 58, 59, 60, 61, 63, 64, 65]
```

2026-11-26 47 → 2026-12-25 65（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `ed43cd532f05` · [字段定义](../../DATASET.md)*
