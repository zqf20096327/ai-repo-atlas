# huggingface/transformers.js

⭐ 16,543 · JavaScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/huggingface/transformers.js) · [官网](https://huggingface.co/docs/transformers.js) · 组织维护

**让 Web 开发者在浏览器本地运行 Transformers 预训练模型**

Hugging Face Transformers 的 JavaScript 实现，与 Python 版 transformers 功能等价、API 相似，通过 ONNX Runtime 在浏览器中直接运行预训练模型，无需服务器。支持 NLP、视觉、音频与多模态共 30 余个任务（部分任务未支持），模型默认从 Hugging Face Hub 加载，可用 Optimum 将 PyTorch/TensorFlow/JAX 模型转换为 ONNX。默认在 CPU（WASM）上运行，可配置 WebGPU；量化选项覆盖 fp32/fp16/q8/q4 以降低带宽占用。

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

- 浏览器内运行模型，无需服务器（ONNX Runtime）
- 支持 NLP/视觉/音频/多模态 30 余类任务及 pipeline API
- WASM（CPU）与 WebGPU（GPU）两种运行后端，WebGPU 仍处实验阶段
- dtype 量化选项（fp32/fp16/q8/q4）优化资源受限环境

## 适用场景

- 在前端页面做文本分类、问答、翻译等 NLP 任务且不传数据到服务器
- 浏览器端运行语音识别或文字转语音
- 网页内做图像分类、目标检测与背景移除

## 场景标签

`语音识别` `语音合成` `目标检测` · 领域:内容生成

## 证据(README 行号)

> L13: Transformers.js is designed to be functionally equivalent to Hugging Face's transformers python library, meaning yo
> L19: Transformers.js uses ONNX Runtime to run models in the browser. The best part about it, is that you can easily conv

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/transformers.js 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 16454 --> 16551
    line [16462, 16465, 16466, 16470, 16479, 16481, 16486, 16491, 16494, 16498, 16499, 16500, 16505, 16510, 16515, 16516, 16522, 16524, 16523, 16526, 16531, 16533, 16534, 16543, 16543]
```

2026-12-02 16,462 → 2027-01-01 16,543（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `6bbdac32e3df` · [字段定义](../../DATASET.md)*
