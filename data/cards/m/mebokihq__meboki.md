# mebokihq/meboki

⭐ 89 · Swift · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/mebokihq/meboki) · [官网](https://meboki.com/) · 个人维护

**macOS 本地语法检查器：本地开源 LLM 修正任意应用中的文本**

菜单栏 macOS 应用，通过 Accessibility 在系统任意文本框（含 Safari、Chrome、Gmail、Notion 等）中检查拼写与语法，以下划线标注并在卡片中应用修正。默认使用捆绑的 llama.cpp 服务器运行 Gemma 4 模型，下载后可离线工作；macOS 26+ 可改用 Apple 端上模型；亦可选配自带 OpenRouter/OpenAI key 的云通道（默认关闭）。文本不离开本机，无账号与遥测。源码 GPL-3.0，签名版应用 7 天试用后进入免费模式，部分功能需许可证。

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

- 捆绑 llama.cpp 服务器运行 Gemma 4，下载后可离线检查
- 通过 Accessibility 在任意应用的文本框中工作，支持⌃⌥G 按需检查
- 支持 Apple 端上模型（macOS 26+）与自带 key 的 OpenRouter/OpenAI 云通道
- 按应用设置 On/Casual/Off，支持英式/美式/加拿大英语及德荷意西语（beta）

## 适用场景

- 在邮件、Slack、Notion 等任意应用中离线修正英文语法
- 处理敏感文本时避免内容上传到云端
- 在 8/16/32 GB 内存的 Mac 上按配置选择本地模型

## 场景标签

 · 领域:文本校对/桌面工具

## 证据(README 行号)

> L6:  An open-source AI model runs on your Mac and fixes your English (and, in beta, German, Dutch, Italian and Spanish) 
> L18: - **Runs on your Mac:** Gemma 4 through a bundled llama.cpp server. Works offline after the model download.

## 星数曲线

```mermaid
xychart-beta
    title "mebokihq/meboki 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 28 --> 94
    line [33, 38, 50, 55, 61, 67, 68, 72, 73, 77, 80, 83, 85, 86, 87, 88, 89, 89]
```

2026-12-04 33 → 2027-01-02 89（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c4668918d8b3` · [字段定义](../../DATASET.md)*
