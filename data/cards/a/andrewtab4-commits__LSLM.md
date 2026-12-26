# andrewtab4-commits/LSLM

⭐ 28 · HTML · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/andrewtab4-commits/LSLM) · [官网](https://huggingface.co/NoMusic/LSLM-1) · 个人维护

**本地运行的小型语言模型，知识存于可替换的知识包并逐条引用来源**

LSLM 将事实从模型权重中剥离，存到磁盘上可添加/替换/组合的知识包中；模型自带搜索工具，自行决定何时检索，答案附 [1][2] 式来源引用，无来源时明确告知而非猜测。安装器经 git clone 后运行脚本完成，下载 uv、llama.cpp、约 270MB 模型（253M 参数 GGUF）与 Simple English Wikipedia 知识包；通过 llama-server 的 OpenAI 风格 API 交互，本地 Web 界面访问。整体应用约需 3 GB 内存，支持 macOS/Windows/Linux 离线运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 知识以 SQLite FTS5 知识包形式存储在磁盘，可随时更换
- 每条事实声明均给出引用来源，无来源不输出
- 253M 参数自训练模型，整个应用约需 3 GB 内存
- 提供 LoRA 微调训练脚本（PyTorch，支持 Apple Silicon 与 NVIDIA）

## 适用场景

- 在不联网的笔记本上运行本地知识问答助手
- 用自建笔记或领域文档构建可替换的知识包
- 研究知识从权重中分离的模型设计

## 场景标签

`RAG` `微调` · 领域:知识与检索

## 证据(README 行号)

> L5: **LSLM is a logical small language model: it reasons and talks, but looks facts up in swappable
> L18: When a question needs a fact, LSLM searches the enabled packs, reads what it found and answers
> L26: * **Small and local.** Runs offline on an ordinary laptop. Packs are searched on disk,

## 星数曲线

```mermaid
xychart-beta
    title "andrewtab4-commits/LSLM 星数(近 8 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-14", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 30
    line [5, 7, 23, 25, 26, 27, 28, 28]
```

2026-12-05 5 → 2026-12-26 28（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a887aa62add8` · [字段定义](../../DATASET.md)*
