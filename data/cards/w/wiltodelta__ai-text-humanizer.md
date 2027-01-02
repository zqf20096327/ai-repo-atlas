# wiltodelta/ai-text-humanizer

⭐ 4 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/wiltodelta/ai-text-humanizer) · [官网](https://huggingface.co/wiltodelta/ai-text-humanizer) · 个人维护

**面向作者本地运行的开源 AI 文本人性化重写模型**

基于 Gemma-4-12B 的开源权重模型，对用户自己撰写或编辑的 AI 草稿进行重写：去除 token 级 LLM 水印分布、平滑 AI 措辞，同时保留技术事实、数字与 Markdown 结构。支持 9 种语言，经 SFT + DPO 两阶段 LoRA 训练，训练数据用 NLI 与数字精确性双重过滤。提供 GGUF（Ollama/llama.cpp）与 Apple Silicon MLX 格式，另有 remove-ai-watermarks Python 包与 CLI；README 提醒用户在发布前复核重写结果，且模型不可用于捏造事实或篡改引用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GGUF 与 Apple Silicon MLX 两种本地运行格式，12B 与 4B 两个规格
- 9 语言支持，重写保持数字精确与 Markdown 结构
- 两阶段 LoRA 训练（SFT + DPO），数据经 NLI 与数字精确性过滤
- 提供 remove-ai-watermarks Python 包与命令行工具

## 适用场景

- 把我自己写的 AI 草稿改写成更自然的表达而不丢失数字与事实
- 在本地处理 Markdown 文件中的 AI 措辞
- 复现或对比之前版本的 Qwen3.5-9B 检查点工作流

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L12: Try the demo, run the model locally, or use the hosted tools at raiw.cc. Project overview: wiltodelta.com/projects/
> L111: This model is built to give authors control over AI-generated drafts they

## 星数曲线

```mermaid
xychart-beta
    title "wiltodelta/ai-text-humanizer 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `51a2a914b399` · [字段定义](../../DATASET.md)*
