# alibaba-damo-academy/ScholarSeed

⭐ 57 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/alibaba-damo-academy/ScholarSeed) · [官网](https://scholarseed.damo.alibaba.com/) · 组织维护 · 中文 README

**给科研人员的本地优先 AI 科研工作台：检索、阅读、写作一体化**

Electron 桌面应用，围绕科研项目组织文献检索、PDF 阅读、AI 问答与学术写作：内置 agentic-search、literature-review、pdf-evidence 等 Skill，回答带可回溯到原文段落的引用；文献元数据接入 OpenAlex、arXiv，可导入本地 PDF/BibTeX/RIS 或连接 Zotero。数据本地存储于 ~/.scholarseed（本地 SQLite），模型服务由用户在设置中自行配置，支持按会话切换模型，API key 保留在本机。macOS（Apple silicon/Intel）与 Windows x64 提供安装包；插件处于 developer preview。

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

- 证据关联的回答：引用可回溯到原文与支撑段落
- 11 个内置 Skill 与 MCP 服务器扩展机制，Codex 为当前包含的 agent 执行器
- 本地优先：本地 SQLite 存储，项目即用户自有的文件夹
- 多模型目录（Qwen/OpenAI/Claude/DeepSeek/GLM/Kimi）及任意 OpenAI 兼容端点

## 适用场景

- 从研究问题出发发现文献并筛选入库
- 阅读 PDF 时对选中文段做解释与翻译并追溯出处
- 基于选定文献生成带审阅检查点的文献综述
- 把个人研究方法封装为可复用的 Skill 工作流

## 场景标签

`知识库管理` `科研工具` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L10:  Search, read, ask, verify, and build, with your own models, using your own skills and plugins, on your own machine
> L47: **1. Install** — grab the installer from **scholarseed.damo.alibaba.com/download.html** (macOS Apple silicon, macOS
> L139: |Provider|Models in catalog|

## 星数曲线

```mermaid
xychart-beta
    title "alibaba-damo-academy/ScholarSeed 星数(近 11 点)"
    x-axis ["2026-11-10", "2026-11-12", "2026-11-13", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-09"]
    y-axis "stars" 38 --> 58
    line [39, 43, 44, 46, 48, 50, 51, 52, 55, 57, 57]
```

2026-11-10 39 → 2026-12-09 57（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `9fb5bb18f6bc` · [字段定义](../../DATASET.md)*
