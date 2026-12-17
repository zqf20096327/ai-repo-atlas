# calderbuild/VibeDoc

⭐ 375 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/calderbuild/VibeDoc) · [官网](https://calderbuild.github.io/projects/) · 个人维护 · 中文 README

**开发者/产品经理用的一行想法生成 PRD 与架构图工具**

输入一句产品想法，生成产品概述、含 Mermaid 图的技术架构、分阶段开发计划及可直接使用的 AI 编码提示词，支持导出 Markdown、Word、PDF、HTML。基于 Gradio 提供 Web 界面，模型经 SiliconFlow API 调用 Qwen2.5-72B-Instruct。本地运行需 Python 3.11+ 与 SiliconFlow API key，亦提供 ModelScope 在线演示与 Docker 部署。定位弥合“有想法”到“开始编码”之间的规划环节。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 生成产品概述、技术架构、开发计划、部署与增长策略五部分方案
- 为 Claude、GitHub Copilot、ChatGPT、Cursor 生成模块级编码提示词
- Mermaid 渲染架构图、流程图与甘特图，导出四种文档格式
- 提供 ModelScope 在线演示与 Docker 部署方式

## 适用场景

- 把一个产品想法快速变成可评审的 PRD 和架构文档
- 为 AI 编码工具批量生成各功能模块的提示词
- 创始人验证想法并准备给投资人看的 MVP 技术方案
- 学生学习架构设计或规划毕业项目

## 场景标签

`AI 写作` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L16: VibeDoc takes a rough product idea and writes the plan you would otherwise spend days on: a product overview, a tec
> L144: - **Model**: Qwen2.5-72B-Instruct via the SiliconFlow API

## 星数曲线

```mermaid
xychart-beta
    title "calderbuild/VibeDoc 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 374 --> 376
    line [375, 375]
```

2026-12-16 375 → 2026-12-17 375（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `18f282b8277f` · [字段定义](../../DATASET.md)*
