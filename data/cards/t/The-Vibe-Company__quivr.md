# The-Vibe-Company/quivr

⭐ 39,689 · Go · MIT · 推送 2026-12-11 · [GitHub](https://github.com/The-Vibe-Company/quivr) · [官网](https://www.thevibecompany.co/en/portfolio/quivr) · 组织维护

**将文档与图像流转化为搜索和警报的开源引擎**

Quivr 是一个开源引擎，通过 HTTP API 或源连接器接收文档与图像，经插件解析文件格式、准备可检索内容，并按警报规则检查新文档。架构由源连接器、归一化器、嵌入处理组成，写入共享索引，支持按需搜索和对新内容持续检查警报。本地运行需 Docker、Go、Python 3.12 等环境，通过 git clone 后 make dev 启动，支持插件扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 2.8 天,年发版 7,117 位贡献者
- 涨星:近 1 天 **+9**(自 20261016 起算)
- 平台:MACOS / LINUX · 协议:OPENAI-API / MCP

## 能力要点

- HTTP API 与源连接器两种内容接入方式
- 插件机制处理文件格式、搜索预处理与警报规则
- 混合检索与嵌入共享索引，支持搜索与警报
- 可自建插件扩展格式、模型与业务规则

## 适用场景

- 把持续流入的文档变成可搜索的知识库
- 对新到内容按规则自动触发警报
- 通过插件接入自定义文件格式与模型

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: Quivr is an open-source engine that turns incoming documents and images into search
> L12:  A flow from source connectors through normalizers and embedding to a shared index for search and alerts.

## 星数曲线

```mermaid
xychart-beta
    title "The-Vibe-Company/quivr 星数(近 20 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 39643 --> 39693
    line [39647, 39652, 39651, 39657, 39656, 39653, 39655, 39654, 39666, 39667, 39670, 39664, 39665, 39667, 39665, 39668, 39673, 39675, 39682, 39689]
```

2026-11-13 39,647 → 2026-12-12 39,689（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `77a0fb0dd371` · [字段定义](../../DATASET.md)*
