# hviana/sema

⭐ 10 · TypeScript · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/hviana/sema) · [官网](https://hviana.github.io/sema/) · 个人维护

**非参数符号推理引擎：以知识沉积替代训练的CPU推理系统**

基于向量符号架构与内容寻址记忆的推理引擎，通过加权自动演绎产生推理；每条答案是对显式事实的推导，可回溯到具体沉积记录。学习即沉积事实，单遍写入立即可用，无训练循环、无梯度、无GPU。输出确定可复现，无采样。提供 Web 聊天二进制应用（Windows/Mac/Linux 单文件下载）与 npm 源码运行方式，另带 Claude 技能形式的科研迭代工作流。非商业许可，商业用途需单独付费授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 向量符号架构上的内容寻址记忆，推理为加权自动演绎
- 答案可逐步回溯至具体事实沉积，全推导可审计
- 学习即沉积：单遍写入即时可用，修改为写入而非再训练
- 提供单文件 Web 聊天二进制与 npm run demo 示例

## 适用场景

- 需要答案可解释、可追溯的领域推理
- 无法联网或不能调用外部 API 的本地部署环境
- 在 CPU 上运行低内存占用的知识推理系统
- 通过沉积事实即时增改知识库

## 场景标签

`知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L14: **A reasoning engine grounded in a _vector-symbolic architecture_ and
> L17: No weights. No gradients. No training loop. No neural network. No GPU.
> L85: Every answer is a **derivation** over explicit facts. No black box. Trace any

## 星数曲线

```mermaid
xychart-beta
    title "hviana/sema 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-16"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-14 10 → 2026-12-16 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `d96426362e3f` · [字段定义](../../DATASET.md)*
