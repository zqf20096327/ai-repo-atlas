# rferrari/boar-app

⭐ 48 · C · MIT · 推送 2026-12-24 · [GitHub](https://github.com/rferrari/boar-app) · [官网](https://boarapp.com) · 个人维护

**手机离线运行的开源 AI 研究助手，回答附来源引文**

BOAR 是一个在手机本地运行的开源研究助手：内置语言模型（llama.cpp 推理）与可选的 Wikipedia 知识库（344 MB 至 13.1 GB），在无网络环境下回答问题，并为每条答案标注可点开的来源段落（Wikipedia、知识包、用户自己的 PDF）。无账号、无服务器、不依赖 Google Play Services，问题不离开手机。Android 版以 Kotlin 原生实现，MIT 许可；iOS/macOS 版在独立仓库。支持插件扩展（计算器、PDF 生成、事实核查等）与 USB 离线装机流程。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 完全离线运行：模型与知识库下载后无需任何连接
- 每条回答附来源引文，可点开原文段落核对
- 支持添加用户自己的 PDF/文档并在本地检索
- 插件系统（计算器、Designer 画图、Press 转 PDF、Guard 核查矛盾等）

## 适用场景

- 飞行、野外、断网等无网络环境下查询资料
- 在不联网的手机上阅读和检索 Wikipedia 与自己的文档
- 需要可核对出处的本地问答
- 为从未联网的手机通过 USB 完成离线安装

## 场景标签

`文档问答` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L11:  AI that works when the internet doesn't.
> L12:  An open-source research assistant that runs on your phone and shows where every answer came from.
> L23: language model and a whole library on your phone, answers in airplane mode, and shows you the
> L26: - **Private by design.** No account, no server, no Google Play Services. Your questions never
> L35: - **Open source.** Native Kotlin on llama.cpp, MIT

## 星数曲线

```mermaid
xychart-beta
    title "rferrari/boar-app 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-10", "2026-12-23", "2026-12-24"]
    y-axis "stars" 44 --> 49
    line [45, 46, 47, 48, 48]
```

2026-11-25 45 → 2026-12-24 48（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `58ac6f83a7bf` · [字段定义](../../DATASET.md)*
