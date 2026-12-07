# 0xPD33/commonplace

⭐ 41 · Rust · Apache-2.0 · 推送 2026-11-14 · [GitHub](https://github.com/0xPD33/commonplace) · [官网](https://askcommonplace.app/) · 个人维护

**Android 离线 AI 研究助手：从本地参考资料生成带引文回答**

面向 Android 的离线研究助手，从手机上存储的 Wikipedia、Wikidata、Wikivoyage 等参考包查找并撰写带引文的答案，无 INTERNET 权限、无 Google Play Services。桌面端预先切分文本并建立索引（BM25+语义检索+重排），手机一次性下载后本地检索生成。Pixel 10 的 Gemma 4 E2B 跑在 Tensor G5 NPU，其他机型经 llama.cpp 在 CPU 运行 Ling-3.0-tiny 或 MiniCPM5-2B。安装 APK 后从浏览器下载资料包导入，首次导入需约两倍文件大小的空闲存储。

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

- 答案逐句附引文，可点开引文查看出处与许可
- 无 INTERNET 权限，Android 层面阻断网络
- Pixel 10 上 Gemma 4 E2B 运行于 Tensor G5 NPU（首字约 1.3 s）
- 混合检索：tantivy BM25 + 二值码 IVF 语义检索 + 重排

## 适用场景

- 在无网络环境下（飞行模式/离网设备）查询参考资料
- 比较两个事物并获得逐句可核验的答案
- 在 GrapheneOS 等去谷歌化系统上使用本地 AI 助手

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: Commonplace is an offline research assistant for Android. You ask a question, and it answers from Wikipedia and othe
> L5: On a Pixel 10, Gemma 4 E2B writes the answer on the Tensor G5 NPU: the first word comes after about 1.3 seconds and 
> L93: |Explanation, comparison, synthesis and reasoning|A comparison runs one search for each item and computes ratios fr

## 星数曲线

```mermaid
xychart-beta
    title "0xPD33/commonplace 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-18", "2026-11-20", "2026-11-21", "2026-12-06", "2026-12-07"]
    y-axis "stars" 23 --> 42
    line [24, 34, 35, 36, 37, 38, 39, 40, 41, 41]
```

2026-11-02 24 → 2026-12-07 41（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c1e0fbd6cb8a` · [字段定义](../../DATASET.md)*
