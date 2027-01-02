# Uminosachi/open-llm-webui

⭐ 48 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/Uminosachi/open-llm-webui) · 个人维护

**在浏览器本地运行紧凑型开源 LLM 与多模态模型的 WebUI**

基于 Gradio 的 Web 应用，用于在本地执行相对紧凑的开源大语言模型。提供三个标签页：transformers（含 CPU 执行开关与 bitsandbytes 4/8-bit 量化）、llama.cpp（加载 GGUF 文件，放入 models 目录即可在 UI 中使用）、LLaVA 多模态（上传图像并输入相关 prompt）。模型通过 Hugging Face 下载，部分模型需先申请访问权并登录；支持 input_prompts.json 批量连续处理提示词，以及基于 TranslateGemma 的日英互译选项（需额外下载约 8.6 GB 与约 3.5 GB VRAM）。已知限制：Mac 上运行 LLaVA 模型会报错。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- transformers / llama.cpp / LLaVA 三个标签页分别运行文本与多模态模型
- 任意 GGUF 文件放入 models 目录即可出现在 llama.cpp 标签页
- 支持 4-bit/8-bit 量化与 CPU 执行模式
- 内置日英互译选项与 input_prompts.json 批量提示词处理

## 适用场景

- 本地浏览器和 UI 中运行小参数量开源对话模型
- 上传图片用多模态模型生成回答
- 在不联网的机器上用 GGUF 文件做推理
- 批量提交多个提示词连续生成

## 场景标签

`聊天机器人` `多模态` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L3: This repository contains a web application designed to execute relatively compact, locally-operated Large Language M
> L246: ### transformers tab
> L251: ### llama.cpp tab
> L255: ### LLaVA tab

## 星数曲线

```mermaid
xychart-beta
    title "Uminosachi/open-llm-webui 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 46 --> 49
    line [47, 48, 48]
```

2026-12-04 47 → 2027-01-02 48（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `bbb5ba0da172` · [字段定义](../../DATASET.md)*
