# itsyuimorii/obsidian-gemma4-litert-wiki

⭐ 26 · TypeScript · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/itsyuimorii/obsidian-gemma4-litert-wiki) · [官网](https://gemma-wiki-demo.vercel.app/tour.html) · 个人维护

**在 Obsidian 内本地运行 Gemma 4 的笔记维基插件**

Obsidian 社区插件，通过 LiteRT-LM 与 WebGPU 在 Obsidian 进程内运行 Gemma 4 E4B（约 3 GB，首次下载），实现 Karpathy LLM-wiki 模式：为每条笔记生成摘要卡、统一标签词汇、概念页与笔记间链接，并提供来源由插件列出的三种聊天模式、测验/闪卡与矛盾/出处检查。原始笔记不被模型修改，全部输出为 vault 内 Markdown，操作记录写入 log.md。仅限桌面端，需要 WebGPU 与约 3 GB 磁盘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型经 LiteRT-LM/WebGPU 在 Obsidian 进程内本地推理，一次性下载后离线运行
- Karpathy LLM-wiki：卡片、索引、概念页、标签与链接，全部为 Markdown
- 14 条命令含 Quiz、Flashcards、Find gaps，可通过 skills/ 目录自定义命令
- 原始笔记不可变约束：写入操作均需预览，来源由插件而非模型列出

## 适用场景

- 在已有笔记库上构建交叉链接的知识维基
- 对单个笔记或整个 vault 进行带来源的离线问答
- 从笔记生成测验与闪卡进行复习
- 发现笔记之间的矛盾与知识缺口

## 场景标签

`知识库管理` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3:  AI for the notes you already have, running inside Obsidian. No API key, no Ollama, no server: install the plugin, a
> L12:  Runtime: LiteRT-LM
> L13:  GPU: WebGPU
> L112: It implements **Andrej Karpathy's LLM-wiki pattern**: your raw notes are never modified *by the model* — the immut

## 星数曲线

```mermaid
xychart-beta
    title "itsyuimorii/obsidian-gemma4-litert-wiki 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-12", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2027-01-02"]
    y-axis "stars" 19 --> 27
    line [20, 21, 22, 23, 24, 25, 26, 26]
```

2026-12-03 20 → 2027-01-02 26（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `47706e98fe8c` · [字段定义](../../DATASET.md)*
