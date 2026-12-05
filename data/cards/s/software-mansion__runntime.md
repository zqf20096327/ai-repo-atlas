# software-mansion/runntime

⭐ 131 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/software-mansion/runntime) · [官网](http://docs.swmansion.com/runntime/) · 组织维护

**在 Web/Electron/React Native 上本地 GPU 运行 AI 模型的框架**

基于 TypeGPU 构建的 Web 端神经网络推理引擎，支持在浏览器、Electron 与 React Native 中于本地 GPU 运行模型。以单一 npm 包提供两个入口：zoo 提供 19 个覆盖 9 类任务（语音转文字、文生语音、目标检测、实例分割、姿态估计、深度估计、图像分类、嵌入、隐私过滤）的即用模型；core 提供 PyTorch 风格语义的组合构建块（Beta，API 可能变动）。模型直接从 PyTorch 权重运行，无需转换，纯 TypeScript 实现，无 WASM 与本地二进制。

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

- zoo 提供 19 个模型、9 类任务，一次函数调用加载运行
- 数据全程留在 GPU，输入到输出不经 CPU
- 模型直接从 PyTorch 权重运行，无需导出转换
- 纯 TypeScript 实现，同一代码运行于 Web/Electron/React Native

## 适用场景

- 在浏览器中本地运行语音识别、目标检测等模型，数据不出设备
- 在 React Native/Electron 应用中集成本地推理能力
- 用 core 构建块以 PyTorch 风格语义组合自定义模型
- 从 transformers.js 迁移到本引擎而保留现有代码

## 场景标签

`推理引擎` `语音识别` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L7: **ruNNtime is a high-performance framework for running AI
> L14: - **`runntime/zoo`** - ready-to-run models for speech, vision and text. One function call gives you a running model
> L15: - **`runntime/core`** - the building blocks behind them, for composing your own models with PyTorch-like semantics.

## 星数曲线

```mermaid
xychart-beta
    title "software-mansion/runntime 星数(近 13 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-19", "2026-11-20", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 93 --> 134
    line [111, 96, 119, 121, 123, 124, 125, 126, 127, 128, 129, 130, 131]
```

2026-11-02 111 → 2026-12-05 131（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ce1054065b57` · [字段定义](../../DATASET.md)*
