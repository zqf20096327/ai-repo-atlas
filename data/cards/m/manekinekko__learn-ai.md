# manekinekko/learn-ai

⭐ 5 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/manekinekko/learn-ai) · [官网](https://learn-ai.wassim.dev) · 个人维护

**浏览器内可视化 LLM 原理的教学交互场**

一个开源交互式教学站点，用一个 9,552 参数、纯 TypeScript 从零实现的 decoder-only transformer（Llama 风格，无 ML 库）在浏览器中演示 LLM 的逐步工作流程：BPE 分词、注意力、softmax 采样、KV cache、DPO 偏好调优、量化、RAG 等均有可操作实验。面向用过 ChatGPT/Claude 等产品但不了解内部机制的人。构建为纯静态站点，无服务器、无 API key、无注册，输入不外传。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置从零实现的 9,552 参数 transformer，浏览器内实时推理与训练
- 10 格棋盘游戏逐步演示推理管线（BPE→注意力→采样→KV cache）
- 可交互实验：DPO 偏好调优、2/4/8/32-bit 模拟量化、幻觉与上下文溢出演示
- 术语表与数学面板均链接模型自身 src/model/ 源码

## 适用场景

- 直观理解 LLM 从输入到输出的每一步计算
- 亲手训练小模型并观察 loss 下降与预测变化
- 通过实验理解 DPO、RAG、量化等概念

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L14: An open-source, interactive playground that shows **what a large language model (LLM) does, step by step**, using a
> L16: It is built for people who use ChatGPT, Claude, Gemini or Copilot but have never seen inside one. Plain words come 
> L43: |**7 · Glossary**|Every term, plain name first, technical name beside it, with "in real LLMs" notes citing publishe

## 星数曲线

```mermaid
xychart-beta
    title "manekinekko/learn-ai 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-28", "2026-12-30"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-14 3 → 2026-12-30 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `2eb59301c219` · [字段定义](../../DATASET.md)*
