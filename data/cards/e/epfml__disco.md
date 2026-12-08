# epfml/disco

⭐ 195 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/epfml/disco) · [官网](https://discolab.ai) · 组织维护

**让非技术用户在浏览器里协作训练模型、不共享原始数据**

DISCO 是一个免代码、免安装的浏览器平台，基于联邦学习与去中心化学习，让多个数据持有方在不共享原始数据的前提下共同训练机器学习模型：参与方仅上传模型更新（而非数据），更新经安全聚合得到训练后的模型。技术栈为 JavaScript/TypeScript，通过 TF.js 在浏览器内运行深度学习任务，去中心化模式经 WebRTC 点对点通信。用户可在 DISCOllaboratives 页面使用 GPT2、MNIST、CIFAR-10 等示例任务，或在自定义训练页面上传初始模型、选择训练方式后无需编码地创建自己的协作任务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯浏览器运行，免代码免安装，非专业用户可参与协作训练
- 支持联邦（中心服务器聚合）与去中心化（WebRTC 点对点）两种模式
- 经 TF.js 运行任意深度学习任务与模型架构
- 内置 GPT2、Titanic、MNIST、CIFAR-10 等示例 DISCOllaboratives

## 适用场景

- 多个机构或个人在不交换数据的前提下共同训练模型
- 在不写代码的情况下创建自定义协作训练任务
- 教学或科研中演示联邦/去中心化学习流程

## 场景标签

`模型训练` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: DISCO leverages federated :star2: and decentralized :sparkles: learning to allow several data owners to collaborativ
> L24: - DISCO has a _public model – private data_ approach
> L33: - DISCO runs arbitrary deep learning tasks and model architectures in your browser, via TF.js

## 星数曲线

```mermaid
xychart-beta
    title "epfml/disco 星数(近 6 点)"
    x-axis ["2026-11-08", "2026-11-12", "2026-11-16", "2026-12-02", "2026-12-07", "2026-12-08"]
    y-axis "stars" 190 --> 196
    line [191, 192, 193, 194, 195, 195]
```

2026-11-08 191 → 2026-12-08 195（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `02b435d2f435` · [字段定义](../../DATASET.md)*
