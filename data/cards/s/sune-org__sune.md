# sune-org/sune

⭐ 51 · JavaScript · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/sune-org/sune) · [官网](https://sune.planetrenox.com) · 个人维护

**BYOK 的多模型聊天应用：浏览器与安卓端使用自有 API key**

Sune 是一个浏览器聊天应用与 Android App（apk），用户自带 API key 接入 OpenRouter、OpenAI、Google、Anthropic 等模型，无账号、本地存储对话。核心机制是 Sune 模块：每个 sune 封装模型、采样设置、系统提示词及可选 HTML/JS 脚本，可创建、切换和分享，内置商店可安装现成 sune。支持多附件（图片/PDF/音视频）、LaTeX 与图表渲染、联网搜索、思维链与图像生成，线程与 sune 可通过 GitHub 仓库手动同步备份。回复经由开源代理中转以保持流式，代理不记录提示词。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型名前缀选择 provider，一个 OpenRouter key 即可使用多种模型
- Sune 模块：模型+设置+系统提示词+可选 HTML/JS 界面，可分享并可从内置商店安装
- 锁屏或切换应用后回复继续生成，不中断
- GitHub 同步：每个线程存为可浏览的 JSON 文件

## 适用场景

- 在手机浏览器或安卓上用自有 key 与任意模型聊天
- 为不同任务创建不同 persona/模型配置并跨设备同步
- 在聊天中直接渲染公式、图表与分子结构

## 场景标签

`聊天机器人` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A chat app for every AI model, in your browser or on your phone.
> L6:  Bring your own API key. No account, no tracking, and your chats stay on your device.
> L17: - **Any model, your key.** OpenRouter, OpenAI, Google and Anthropic keys all work. A prefix on the model name picks

## 星数曲线

```mermaid
xychart-beta
    title "sune-org/sune 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-19", "2026-11-29", "2026-12-05", "2026-12-06"]
    y-axis "stars" 47 --> 52
    line [48, 49, 50, 51, 51]
```

2026-11-06 48 → 2026-12-06 51（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `bff223bacf79` · [字段定义](../../DATASET.md)*
