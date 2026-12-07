# huggingface/transformers.js

⭐ 16,481 · JavaScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/huggingface/transformers.js) · [官网](https://huggingface.co/docs/transformers.js) · 组织维护

**在浏览器中直接运行 Transformer 模型的 JavaScript 库**

Transformers.js 是 Hugging Face 官方的 JavaScript 库，提供与 Python transformers 库功能等价的 pipeline API，通过 ONNX Runtime 在浏览器端运行预训练模型，无需服务器。支持 NLP（分类、问答、摘要、翻译、文本生成）、视觉（检测、分割、深度估计）、音频（语音识别、语音合成）及多模态任务。默认 WASM/CPU 运行，可切换 WebGPU；默认加载 Hub 托管模型与预编译 WASM，支持自定义模型路径与量化选项（fp32/fp16/q8/q4）。经 NPM 安装或 CDN 直接引入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 3.1 天,年发版 9,77 位贡献者
- 涨星:近 1 天 **-1**(自 20261016 起算)
- 安装:npm 包 `@huggingface/transformers` 月下载 15,767,003

## 能力要点

- 与 Python transformers 等价的 pipeline API，支持各模态常见任务
- 基于 ONNX Runtime 在浏览器本地运行模型，无需服务器
- 支持 WASM（CPU）与 WebGPU（GPU）两种运行后端
- 支持 q8/q4 等量化选项以降低带宽与提升性能

## 适用场景

- 在网页端实现文本分类、问答、翻译等 NLP 功能
- 浏览器内运行语音识别或语音合成
- 网页端图像分类、目标检测与背景移除
- 零样本图像/音频分类等多模态演示应用

## 场景标签

`语音合成` `语音识别` `目标检测` `推理引擎` · 领域:内容生成

## 证据(README 行号)

> L13: Transformers.js is designed to be functionally equivalent to Hugging Face's transformers python library, meaning yo
> L19: Transformers.js uses ONNX Runtime to run models in the browser. The best part about it, is that you can easily conv

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/transformers.js 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 16359 --> 16492
    line [16370, 16407, 16411, 16413, 16416, 16417, 16418, 16423, 16425, 16427, 16435, 16438, 16440, 16446, 16453, 16458, 16459, 16460, 16461, 16459, 16462, 16465, 16466, 16470, 16479, 16481]
```

2026-11-07 16,370 → 2026-12-07 16,481（+111）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `97f83827d59d` · [字段定义](../../DATASET.md)*
