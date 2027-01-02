# chrisimmel/calliope

⭐ 12 · Python · 推送 2026-11-25 · [GitHub](https://github.com/chrisimmel/calliope) · 个人维护

**面向艺术家的 agentic 框架：生成动态多模态互动艺术作品**

实验性的 agentic 框架，将大语言模型、图像生成模型、计算机视觉与向量数据库组合起来，构建能感知周围环境（看见、听见、反应）并动态生成图像、视频、文本与声音的互动艺术作品。核心是框架、服务与 API：接受图像、文本、语音输入，经艺术家自定义的 AI 模型流水线处理后输出多媒体内容；处理由可插拔的 story strategies 模块驱动，供艺术家-工程师实验与扩展。自带浏览器客户端 Clio，并支持 ESP32-Sparrow 自制硬件设备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 可插拔 story strategies 模块驱动的多模态生成流水线
- 图像经多模态 LLM 与 Azure 计算机视觉 API 联合解读
- 基于 Pinecone 的语义检索与定时 ETL 索引
- 支持任意 API 可达的商业或开源模型

## 适用场景

- 构建能对观众、环境声音与图像做出反应的互动装置
- 通过 Clio 浏览器客户端用照片或语音发起并续写故事
- 为叙事型生成艺术作品定制可复用的交互策略

## 场景标签

`Agent 框架` `多模态` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L15: Calliope is an experimental agentic framework that brings modern AI tools like generative AI (large language models
> L19: * Processing is driven by pluggable modules called _story strategies_ (or "storytellers" in Clio parlance), meant t
> L21: * AI models can be any commercial or open source models accessible by API. Example providers include OpenAI, Anthro

## 星数曲线

```mermaid
xychart-beta
    title "chrisimmel/calliope 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-31 11 → 2027-01-02 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `3a5f11e273bd` · [字段定义](../../DATASET.md)*
