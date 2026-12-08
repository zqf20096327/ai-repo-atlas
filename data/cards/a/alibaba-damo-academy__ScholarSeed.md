# alibaba-damo-academy/ScholarSeed

⭐ 57 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/alibaba-damo-academy/ScholarSeed) · [官网](https://scholarseed.damo.alibaba.com/) · 组织维护 · 中文 README

**面向研究者的本地优先学术工作台：检索、阅读、溯源写作**

基于 Electron 的桌面学术研究工作台，将 PDF 阅读、文献库、检索问答与写作整合在同一研究项目中。核心机制包括引用可回溯到原文位置的溯源答案、跨任务持久化的研究记忆（全局与项目两层 Markdown 文件）、以 Skills/Plugins/MCP 服务器扩展的研究工作流。数据存于本地 SQLite，模型接入支持目录内多家服务及任意 OpenAI 兼容端点，密钥保留在本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 引用可回溯到来源原文位置的证据核查机制
- Skills 工作流：agentic-search、literature-review、pdf-evidence 等 11 个内置技能
- 全局与项目两层研究记忆，以 Markdown 文件形式发布
- 本地 SQLite 存储，模型目录含 Alibaba/OpenAI/Anthropic/DeepSeek/GLM/Kimi 及任意 OpenAI 兼容端点

## 适用场景

- 从研究问题出发做文献检索并生成结构化综述
- 阅读 PDF 时选中文本让 AI 解释并核对原文证据
- 跨任务积累项目笔记与研究记忆避免重复重建上下文
- 把实验室研究方法封装为可复用的 Skills 工作流

## 场景标签

`科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L10:  Search, read, ask, verify, and build, with your own models, using your own skills and plugins, on your own machine
> L13:  PDF reader · Literature library · Evidence-linked answers · Research skills · Your models · Local-first
> L139: |Provider|Models in catalog|

## 星数曲线

```mermaid
xychart-beta
    title "alibaba-damo-academy/ScholarSeed 星数(近 12 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-08"]
    y-axis "stars" 37 --> 58
    line [38, 39, 43, 44, 46, 48, 50, 51, 52, 55, 57, 57]
```

2026-11-08 38 → 2026-12-08 57（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e77db7cee9ba` · [字段定义](../../DATASET.md)*
