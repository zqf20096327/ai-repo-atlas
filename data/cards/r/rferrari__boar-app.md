# rferrari/boar-app

⭐ 48 · C · MIT · 推送 2026-12-22 · [GitHub](https://github.com/rferrari/boar-app) · [官网](https://boarapp.com) · 个人维护

**手机端离线 AI 研究助手，答案附来源引用**

运行在 Android 手机上的开源离线研究助手：内置语言模型（基于 llama.cpp，Kotlin 原生实现）与本地知识库，可在无网络状态下回答问题，每条答案附带可点开的来源引用（Wikipedia、知识包、本地文档）。无需账号、服务器或 Google Play Services，数据不出手机。安装方式为下载 APK 或从源码构建；支持插件扩展（计算器、PDF 生成、事实核对等），另有 iOS/macOS 独立仓库。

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

- 离线运行：语言模型与知识库均在手机本地，飞行模式下可回答
- 每条答案附来源引用，可点开查看原文段落
- 知识包可选：英语/葡萄牙语 Wikipedia，344 MB 至 13.1 GB 多种规模，含主题包
- 插件系统：内置计算器、Designer（手机端绘图）、Guard（数字自检）等可开关工具

## 适用场景

- 无网络环境（航班、野外、断电）下查阅资料并提问
- 在手机上对自己的 PDF 和文档做本地问答
- 需要答案可溯源核验的离线研究场景

## 场景标签

`科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L11:  AI that works when the internet doesn't.
> L22: Ask anything, anywhere: on a plane, deep in the backcountry, in a blackout. BOAR puts a
> L35: - **Open source.** Native Kotlin on llama.cpp, MIT

## 星数曲线

```mermaid
xychart-beta
    title "rferrari/boar-app 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-11-29", "2026-12-10", "2026-12-23"]
    y-axis "stars" 44 --> 49
    line [45, 46, 47, 48]
```

2026-11-24 45 → 2026-12-23 48（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0a93ee0ad1ba` · [字段定义](../../DATASET.md)*
