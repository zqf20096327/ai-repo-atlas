# IgnitionAI/ignition

⭐ 25 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/IgnitionAI/ignition) · [官网](https://ignitionai.dev/) · 组织维护

**给 JS/Three.js 创意开发者的浏览器内强化学习训练框架**

TypeScript 编写的强化学习框架，以 pnpm monorepo 组织：开发者实现 5 个方法的 TrainingEnv 接口后调用 env.train('dqn'|'ppo'|'qtable') 训练智能体，框架自动推断网络结构与超参数。训练基于 TensorFlow.js 在浏览器内运行（WebGPU/WebGL/WASM/CPU 自动选择），支持训练加速倍率、checkpoint 保存加载与 HuggingFace Hub 持久化，并可导出 TF.js→ONNX 以部署到 Unity/Unreal/Python 等（导出需独立 Python 转换步骤）。附 10 个供 AI 编程助手使用的 Agent Skills 与演示（含 Circuit Racing 赛车 demo）。当前为 v0.1 首次公开发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 TrainingEnv 接口 5 个方法即可训练，无需写神经网络代码
- 浏览器内训练，TF.js 后端 WebGPU>WebGL>WASM>CPU 自动选择
- 训练→ONNX 导出管线，可部署至 Unity Sentis、Unreal NNE、Python、C++
- 提供 10 个 Agent Skills 与 llms.txt 供 AI 编程助手使用

## 适用场景

- 在 Three.js/R3F 场景中让智能体实时学习行为
- 将浏览器训练的策略导出 ONNX 后部署到游戏引擎或边缘设备
- 让 AI 编程助手掌握框架 API 并自动搭建训练环境

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L12: IgnitionAI is an open-source RL framework built for creative developers working with **Three.js**, **React Three Fi
> L7: > **The ML-Agents of the JavaScript creative ecosystem.**
> L19: - **Browser-native.** TensorFlow.js with WebGPU > WebGL > WASM > CPU auto-selection. No install, no CUDA, no server

## 星数曲线

```mermaid
xychart-beta
    title "IgnitionAI/ignition 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-18", "2026-12-26"]
    y-axis "stars" 24 --> 27
    line [26, 25, 25]
```

2026-11-27 26 → 2026-12-26 25（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `83d4ee81d29e` · [字段定义](../../DATASET.md)*
