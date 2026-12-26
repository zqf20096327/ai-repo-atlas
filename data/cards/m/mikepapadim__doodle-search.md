# mikepapadim/doodle-search

⭐ 5 · Java · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/mikepapadim/doodle-search) · 个人维护

**边画边识别的涂鸦搜索演示：GPU 上命名并找相似涂鸦**

纯 Java 的网页涂鸦演示：用户在页面上作画，WebSocket 以每秒最多十二次的频率把笔画发给 Micronaut 服务器；jitNN 构建的卷积网络（2.5M 参数，345 类）给出前五个类别名，同时两个 GPU 内核以相关度对比约一百万条 Quick, Draw! 涂鸦并返回最接近的 24 条，全程约 1 ms，无索引、逐条扫描。TornadoVM 在运行时把 Java 字节码编译为 CUDA C++；支持把搜索切到 CPU 多线程。权重随仓库附带，可用 --train 用 340 万涂鸦重训。需要 Linux x86-64、2GB 显存以上的 NVIDIA GPU 及 CUDA 12.6+。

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

- jitNN 惰性记录操作并编译为单一 TornadoVM 任务图，单图推理约 0.2 ms
- 暴力相关度搜索无索引，100 万涂鸦约 1 ms，支持一键切换 CPU 多线程
- 页面可查看 Java 源码与 TornadoVM 生成的 CUDA C++
- jbang doodles --train 可在 RTX 4090 上约 22 分钟重训网络

## 适用场景

- 在网页上画涂鸦，实时看网络的分类猜测
- 对比自己的画作与一百万条 Quick, Draw! 数据中最相似的涂鸦
- 研究 Java 生态下 GPU 训练与推理的实现方式

## 场景标签

`目标检测` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: Draw something. While the pen moves, a neural network names it, and the GPU compares it with a million doodles that 
> L6: It is all Java. The network is built, trained and run with jitNN. The search is two
> L7: kernels in this repository, and it has no index: it looks at every doodle, in 1 ms. TornadoVM

## 星数曲线

```mermaid
xychart-beta
    title "mikepapadim/doodle-search 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-23 4 → 2026-12-26 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c4f10842dc65` · [字段定义](../../DATASET.md)*
