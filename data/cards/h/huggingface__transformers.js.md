# huggingface/transformers.js

⭐ 16,523 · JavaScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/huggingface/transformers.js) · [官网](https://huggingface.co/docs/transformers.js) · 组织维护

**在浏览器中直接运行 Transformer 模型的 JavaScript 库**

功能上与 Hugging Face transformers Python 库等效的 JavaScript 库：基于 ONNX Runtime 在浏览器中运行预训练模型，API 与 Python 版 pipeline 形式相近。支持自然语言处理、计算机视觉、音频、多模态等多类任务（填词、问答、摘要、翻译、文本生成、目标检测、语音识别、文本转语音等）。默认经 WASM 在 CPU 运行，可切换 WebGPU；提供量化选项（fp32/fp16/q8/q4）以降低带宽。模型可经 Optimum 从 PyTorch 转为 ONNX。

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

- 基于 ONNX Runtime 在浏览器本地运行预训练模型，无需服务器
- API 与 transformers Python 库的 pipeline 形式相近
- 支持 WASM/CPU 与 WebGPU/GPU 两种设备路径
- 提供 fp32/fp16/q8/q4 量化选项与 ONNX 模型转换路径

## 适用场景

- 在网页前端直接做文本分类、问答、摘要等 NLP 推理
- 浏览器端图像分类、目标检测、分割等视觉任务
- 网页内语音识别与文本转语音
- 在受限环境下用量化模型降低加载带宽

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L13: Transformers.js is designed to be functionally equivalent to Hugging Face's transformers python library, meaning yo
> L19: Transformers.js uses ONNX Runtime to run models in the browser. The best part about it, is that you can easily conv

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/transformers.js 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 16439 --> 16531
    line [16446, 16453, 16458, 16459, 16460, 16461, 16459, 16462, 16465, 16466, 16470, 16479, 16481, 16486, 16491, 16494, 16498, 16499, 16500, 16505, 16510, 16515, 16516, 16522, 16524, 16523]
```

2026-11-24 16,446 → 2026-12-23 16,523（+77）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `80142ccafe15` · [字段定义](../../DATASET.md)*
