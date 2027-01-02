# vallomar/AI-Summerizer-A-Q-App

⭐ 15 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/vallomar/AI-Summerizer-A-Q-App) · [官网](https://ai-summerizer-a-q-app.vercel.app) · 个人维护

**本地运行的文本摘要与抽取式问答应用，生成复习笔记**

基于 Hugging Face Transformers 本地模型的 Streamlit/Gradio 双界面应用：将文本转为摘要、带答案的复习问题；答案为原文抽取片段并附置信度分数，支持英/法/阿三语（自动检测或手动选择），可导出 TXT/PDF。摘要、提问、回答分别使用三个 mT5/XLM-R 模型，首次运行时按需下载。限制包括摘要与提问仅使用前 512 tokens、提问模型为通用模型常回退到泛化问题、阿拉伯语不支持 PDF 导出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Streamlit 与 Gradio 两种界面，Gradio 支持生成公开链接
- 抽取式问答：答案为原文片段并附置信度分数
- 三语支持（英/法/阿），模型本地运行无需 API key
- 内置 10 篇机器学习样例文档，支持 JSONL 自定义文档

## 适用场景

- 把课程或文章整理成复习摘要与自测问答
- 离线私密处理文本，不经过外部 API
- 为英法阿三语材料生成本地学习笔记

## 场景标签

`文档问答` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L16: - **Revision questions with answers.** Each answer is a passage taken from your text, not invented, and comes with 
> L64: |Summary|`csebuetnlp/mT5_multilingual_XLSum`|
> L19: - **Private.** After the models are downloaded, your text is processed on your computer.

## 星数曲线

```mermaid
xychart-beta
    title "vallomar/AI-Summerizer-A-Q-App 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 17
    line [16, 15, 15]
```

2026-12-31 16 → 2027-01-02 15（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `3413c7b7ef1b` · [字段定义](../../DATASET.md)*
