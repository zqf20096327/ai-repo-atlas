# mebokihq/meboki

⭐ 86 · Swift · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/mebokihq/meboki) · [官网](https://meboki.com/) · 个人维护

**macOS 本地隐私语法检查器：开源自托管 LLM 修正任意应用中的英文**

菜单栏应用，通过捆绑的 llama.cpp 服务器在 Apple Silicon Mac 上本地运行 Gemma 4 模型，借助 Accessibility 接口读取并修正任意应用文本框中的拼写与语法错误，文本不离开本机。支持 Apple Intelligence 设备端模型作为零下载选项，可选接入自有 OpenRouter/OpenAI key 的云端检查。提供打字即检、快捷键按需检查、下划线与弹出卡片式修正确认、逐应用开关。已知限制：不适用于 Google Docs 等画布编辑器，需应用暴露 Accessibility 文本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地运行 Gemma 4（捆绑 llama.cpp server），离线可用，文本不上传
- 支持任意应用的文本框，含 Safari/Chrome 与 Gmail、Notion、Obsidian 等网页编辑器
- 支持英语（美/英）、德语、荷兰语、意大利语、西班牙语（beta）
- 可选自有 OpenRouter/OpenAI key 的云端检查，默认关闭

## 适用场景

- 在任意应用中写英文时获得本地隐私的语法修正
- 无网络环境下离线检查文本
- 对隐私敏感、不愿注册账号或发送遥测的用户

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L6:  An open-source AI model runs on your Mac and fixes your English (and, in beta, German, Dutch, Italian and Spanish) 
> L18: - **Runs on your Mac:** Gemma 4 through a bundled llama.cpp server. Works offline after the model download.

## 星数曲线

```mermaid
xychart-beta
    title "mebokihq/meboki 星数(近 21 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25"]
    y-axis "stars" 12 --> 92
    line [18, 22, 27, 28, 29, 31, 33, 38, 50, 55, 61, 67, 68, 72, 73, 77, 80, 83, 85, 86, 86]
```

2026-11-26 18 → 2026-12-25 86（+68）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a0663fd62043` · [字段定义](../../DATASET.md)*
