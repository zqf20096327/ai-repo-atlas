# huggingface/transformers.js

⭐ 16,531 · JavaScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/huggingface/transformers.js) · [官网](https://huggingface.co/docs/transformers.js) · 组织维护

**在浏览器中直接运行 Transformers 模型的 JavaScript 库**

Transformers.js 是与 Hugging Face transformers Python 库功能等价的 JavaScript 库，基于 ONNX Runtime 在浏览器中运行预训练模型，无需服务器。覆盖 NLP、计算机视觉、音频、多模态等模态的常见任务，提供与 Python 版相同的 pipeline API；默认经 WASM 在 CPU 运行，可切换 WebGPU，支持 fp32/fp16/q8/q4 量化以降低带宽。可通过 npm 或 CDN 引入，也支持 Node 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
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

- 与 Python transformers 库功能等价，支持 pipeline API
- 基于 ONNX Runtime 在浏览器中运行，无需服务器
- 支持 WASM（CPU）与 WebGPU（GPU），可选 fp32/fp16/q8/q4 量化
- 支持 NLP、视觉、音频、多模态等多类任务与架构列表

## 适用场景

- 在网页中直接做文本分类、问答、翻译等任务而不搭建后端
- 浏览器端语音识别与文字转语音
- 在浏览器中做图像分类、目标检测与背景移除
- 把已训练的 PyTorch 模型经 Optimum 转为 ONNX 在 Web 上运行

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: Run 🤗 Transformers directly in your browser, with no need for a server!
> L13: Transformers.js is designed to be functionally equivalent to Hugging Face's transformers python library, meaning yo
> L19: Transformers.js uses ONNX Runtime to run models in the browser. The best part about it, is that you can easily conv

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/transformers.js 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 16446 --> 16533
    line [16453, 16458, 16459, 16460, 16461, 16459, 16462, 16465, 16466, 16470, 16479, 16481, 16486, 16491, 16494, 16498, 16499, 16500, 16505, 16510, 16515, 16516, 16522, 16524, 16523, 16526]
```

2026-11-25 16,453 → 2026-12-24 16,526（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4c9a66688083` · [字段定义](../../DATASET.md)*
