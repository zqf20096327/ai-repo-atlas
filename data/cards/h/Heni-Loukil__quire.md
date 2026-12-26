# Heni-Loukil/quire

⭐ 8 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/Heni-Loukil/quire) · 个人维护

**把 git 仓库文件夹变成互链 wiki 与知识图谱的本地 LLM 工具**

读取一个文件夹内的多个 git 仓库，从源码与 git 历史生成交互链接的 Markdown wiki（可作为 Obsidian vault 打开）与离线知识图谱页面，标注谁构建了什么、跨仓库相同想法的关联。回答问题时以导航 wiki 方式逐层下溯到具体代码行，并核验引用的 file:line 是否为 agent 真正打开过的行。默认通过 Ollama 本地运行，作者来自 git 历史、模型不做合并判断除非姓氏一致。提供 build/sync/view/ask/index 等命令，uv tool 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每仓库生成一页一想法的 Markdown wiki，兼容 Obsidian vault
- 作者来自 git 历史而非模型，支持 .mailmap、邮箱、规则与模型多级姓名合并
- 回答中每个 file:line 引用都对照 agent 实际打开的行进行校验
- 默认 Ollama 本地运行，也支持 anthropic/gemini/openai 兼容服务器等提供方

## 适用场景

- 为多个项目代码库生成互链 wiki 与可视化知识图谱
- 查看团队成员各自负责的模块与知识风险（仅一人接触的概念）
- 用本地模型提问代码问题并核验引用出处
- 跨仓库查找同一想法的重复实现

## 场景标签

`知识图谱` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L12: Point quire at a folder of git repositories. It reads the code and the git
> L30: - **Local first**: runs on a laptop GPU with Ollama, so
> L36: pattern: instead of retrieving raw documents at question time, an LLM builds

## 星数曲线

```mermaid
xychart-beta
    title "Heni-Loukil/quire 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-26"]
    y-axis "stars" 6 --> 9
    line [7, 8, 8]
```

2026-12-14 7 → 2026-12-26 8（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `14565b703033` · [字段定义](../../DATASET.md)*
