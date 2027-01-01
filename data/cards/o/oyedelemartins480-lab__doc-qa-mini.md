# oyedelemartins480-lab/doc-qa-mini

⭐ 3 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/oyedelemartins480-lab/doc-qa-mini) · 个人维护

**基于 BM25 的本地文档问答工具：给出答案原句与出处**

命令行文档问答工具：将 Markdown/纯文本文档切分为短片段，用 BM25 打分检索，选出最佳句子并引用原文、标注出处，检索不到关键信息时明确说明。零依赖、无需 API key、无网络，全部本地运行。可选通过 OpenAI 风格 API 接入语言模型生成书面表述，模型被要求引用检索片段，伪造引用会触发警告。核心实现约 80 行，MIT 许可，仅支持 Markdown 与纯文本，PDF 需先转换。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BM25 检索并引用原文句子与行号，输出可验证出处
- 零依赖、无 key、无网络，全部本地运行
- 可选接入 OpenAI 风格 API 的模型，强制引用片段并检测虚构引用
- 检索置信检查：关键词覆盖不足时拒绝作答

## 适用场景

- 对学生手册、笔记等文档提问并定位答案原句
- 本地离线环境下的隐私文档问答
- 作为 RAG 系统的可解释第一版原型

## 场景标签

`文档问答` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L39: The model only sees the passages that were found, has to cite them as `[1]`, and is told to say when the answer isn
> L46: 2. **Score** each with BM25, the formula search engines relied on for decades. Rare words count for more, repeats c

## 星数曲线

```mermaid
xychart-beta
    title "oyedelemartins480-lab/doc-qa-mini 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [4, 3, 3]
```

2026-12-18 4 → 2027-01-01 3（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `91330e07c223` · [字段定义](../../DATASET.md)*
