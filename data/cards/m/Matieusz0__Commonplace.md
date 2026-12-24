# Matieusz0/Commonplace

⭐ 67 · Rust · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/Matieusz0/Commonplace) · 个人维护

**Android 离线 AI 研究助手：本地检索参考资料并生成带引用的回答**

面向 Android 手机的离线问答应用：桌面端预先把 Wikipedia、Wikidata、arXiv 等参考资料切分为短段落并建索引，打包后经浏览器下载导入手机；手机端执行关键词与语义并行检索、交叉编码器重排，再由本地模型撰写带引用的短回答，每条引用可打开核对来源与许可。APK 不申请 INTERNET 权限，Android 系统层面阻断网络。Gemma 4 在 Pixel 10 的 Tensor NPU 上运行，其他机型经 llama.cpp 在 CPU 运行。要求 64 位 ARM、Android 12+、8 GB RAM，资料总量上限 50 GB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无 INTERNET 权限，飞行模式下可完整使用
- 每个回答附引用，可展开查看原文段落、来源与许可
- Pixel 10 上 Gemma 4 经 Tensor NPU 运行，首词中位 1.34 s；其他手机用 llama.cpp 在 CPU 运行
- 基准报告：以 Claude Opus 5.5 联网搜索为基线，Ling 得分为其 64%

## 适用场景

- 无网络环境下在手机上查询百科与医学、旅行等参考内容
- 需要每条回答可溯源核对引用来源的资料查询
- GrapheneOS 等不装 Google Play Services 的设备上的本地 AI 问答

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: Offline AI research assistant for Android. Answers from Wikipedia and other reference packs on the phone, with citat
> L31: A phone is too slow to read Wikipedia for every question. So a desktop computer does the reading once: it splits th
> L40: You see the best passage and its source in under a second. The written answer follows, and you can open each cited 

## 星数曲线

```mermaid
xychart-beta
    title "Matieusz0/Commonplace 星数(近 7 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 16 --> 72
    line [20, 22, 26, 29, 61, 68, 67]
```

2026-12-17 20 → 2026-12-24 67（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `61e139ad9c54` · [字段定义](../../DATASET.md)*
