# Lanerra/saga

⭐ 155 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Lanerra/saga) · 个人维护

**用本地模型的图形化小说写作助手：规划、逐章审阅与修订**

基于 Neo4j 知识图谱与嵌入检索的小说写作系统：从设定出发生成计划，逐章起草、审阅、修订，支持段落级溯源链接、分支出不同结局，完成后导出 Markdown。每本书拥有独立的本地图存储，可启用嵌入做语义搜索。模型自备——接入 Ollama/LM Studio/llama.cpp 等 OpenAI 兼容服务器，不下载权重；支持最长 65,536 输出 token。提供 Linux 桌面安装脚本、macOS 源码运行和 CLI 两条使用路径。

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

- 每本书独立 Neo4j 图存储，段落链接可追溯场景
- 支持 Ollama、LM Studio、llama.cpp 等 OpenAI 兼容后端
- 逐章审阅/修订流程，支持分支出不同结局
- 提供桌面与 CLI 两种使用方式，导出 Markdown

## 适用场景

- 用本地模型逐章创作并审阅长篇小说
- 回溯角色变化所在的段落并改写结局
- 在日语/中文/泰语等无空格语言下按字数写作

## 场景标签

`AI 写作` `知识图谱` `语义搜索` · 领域:内容生成

## 证据(README 行号)

> L3: **Semantic And Graph-enhanced Authoring** helps you write fiction with a local
> L14: Have a writing model running in **Ollama, LM Studio, llama.cpp** or another
> L92:  save**. SAGA gives each book its own local graph. You can enable

## 星数曲线

```mermaid
xychart-beta
    title "Lanerra/saga 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 113 --> 158
    line [116, 137, 146, 149, 151, 153, 154, 155, 155]
```

2026-12-04 116 → 2027-01-02 155（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `58706c5cdc2f` · [字段定义](../../DATASET.md)*
