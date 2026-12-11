# software-mansion/runntime

⭐ 132 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/software-mansion/runntime) · [官网](http://docs.swmansion.com/runntime/) · 组织维护

**在浏览器/Electron/React Native 本地 GPU 运行 AI 模型的引擎**

基于 TypeGPU 构建的 Web 端神经网络推理引擎，以单一 npm 包发布，含 zoo（9 类任务 20 个开箱即用模型：语音转文本、语音合成、目标检测、实例分割、姿态关键点、深度估计、图像分类、嵌入）与 core（PyTorch 风格语义自行组网）两个入口。全部计算在本地 GPU 上通过 WebGPU 执行，数据不离 GPU；模型直接从 PyTorch 权重运行，无需转换；纯 TypeScript 实现，无 WASM 或原生二进制。API 处于 beta 预览，小版本间可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- zoo 提供 20 个模型、9 类任务，一次函数调用加载运行
- 仅面向 WebGPU 的融合 kernel，与 ONNX Runtime Web/LiteRT.js 公开基准数据
- 模型直接从 PyTorch 权重运行，无需导出转换步骤
- 纯 TypeScript，同一代码运行于 Web/Electron/React Native

## 适用场景

- 在浏览器本地运行语音识别、目标检测等模型，数据不出设备
- 在 Electron/React Native 应用中集成端侧推理
- 从 transformers.js 迁移到本引擎而保持代码结构
- 用 core 以 PyTorch 风格语义组合自定义模型

## 场景标签

`推理引擎` `语音识别` `语音合成` `目标检测` · 领域:内容生成

## 证据(README 行号)

> L7: **ruNNtime is a high-performance framework for running AI
> L8: models on the web, in Electron and in React Native.** Everything runs on the
> L15: - **`runntime/core`** - the building blocks behind them, for composing your own models with PyTorch-like semantics.

## 星数曲线

```mermaid
xychart-beta
    title "software-mansion/runntime 星数(近 12 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-19", "2026-11-20", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-10", "2026-12-11"]
    y-axis "stars" 120 --> 133
    line [121, 123, 124, 125, 126, 127, 128, 129, 130, 131, 132, 132]
```

2026-11-12 121 → 2026-12-11 132（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `37886522539f` · [字段定义](../../DATASET.md)*
