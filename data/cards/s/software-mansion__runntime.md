# software-mansion/runntime

⭐ 139 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/software-mansion/runntime) · [官网](http://docs.swmansion.com/runntime/) · 组织维护

**面向 Web/Electron/React Native 的本地 GPU 推理引擎**

基于 TypeGPU 构建的 Web 端神经网络推理框架，纯 TypeScript、仅面向 WebGPU 后端，模型数据全程留在 GPU。以单一 npm 包提供两个入口：zoo 内置 23 个覆盖 10 类任务（语音识别、目标检测、分割、嵌入、翻译、TTS 等）的即用模型；core 提供 PyTorch 风格算子用于组合自定义模型，可直接从 PyTorch 权重运行、无需转换导出。core 处于 beta，API 可能在 minor 版本间变动。README 给出了与 ONNX Runtime Web、LiteRT.js 在同一 GPU 上的基准数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- zoo 提供 23 个模型、10 类任务，一次函数调用即可加载运行
- 纯 TypeScript 实现，无 WASM 与原生二进制，Web/Electron/React Native 共用代码
- 模型直接从 PyTorch 权重运行，无转换导出步骤，输入形状运行时设定
- 融合 kernel、每次调用一次 GPU submit、运行期不重新编译 shader

## 适用场景

- 在浏览器或 Electron 应用中本地运行语音识别与目标检测模型
- 将现有 transformers.js 代码替换为该引擎
- 用 core 的类 PyTorch API 在 Web 上组合自定义模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: **ruNNtime is a high-performance framework for running AI
> L12: It ships as one package, `runntime`, with two entry points:
> L15: - **`runntime/core`** - the building blocks behind them, for composing your own models with PyTorch-like semantics.

## 星数曲线

```mermaid
xychart-beta
    title "software-mansion/runntime 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-15", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 124 --> 140
    line [125, 126, 127, 128, 129, 130, 131, 132, 133, 135, 139, 139]
```

2026-11-25 125 → 2026-12-24 139（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `23cf3c2f7324` · [字段定义](../../DATASET.md)*
