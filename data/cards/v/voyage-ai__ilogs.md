# voyage-ai/ilogs

⭐ 67 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/voyage-ai/ilogs) · [官网](https://voyage-ai.github.io/ilogs/research) · 组织维护

**面向 AI/Agent 日志的压缩、分类与检索工具包**

针对 agent 运行产生的大规模日志，提供三个能力模块：压缩（基于语言模型的无损压缩，支持 NVIDIA GPU、Apple 芯片 GPU 与 CPU 三种运行方式，输出字节级可还原归档）、分类（训练阶段用 LLM 嵌入拟合 n-gram 线性模型，推理阶段仅做 CPU 字典查表，覆盖越狱、提示注入、钓鱼等 9 类安全标签）以及规划中的检索。以 pip 包发布，需 Python 3.11+ 与 C 编译器。项目自述处于早期阶段，检索模块尚未完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 基于语言模型的无损日志压缩，归档跨 GPU/CPU 字节级一致
- 分类器推理阶段无需 LLM，仅为 CPU 上的 n-gram 查表
- 覆盖越狱、提示注入、钓鱼等 9 类安全标签分类
- 提供 Python API 与 CLI（compress/decompress/verify/doctor）

## 适用场景

- 压缩与归档 agent 运行产生的大规模日志
- 对日志批量筛查越狱、提示注入等安全事件
- 科研场景下研究基于语言模型的文本压缩与分类

## 场景标签

`LLM 可观测性` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L10: We will soon be swamped with agent logs, like agent traces recording how swarms built our software or did something
> L47: Flagging logs (ex. for jailbreaks or prompt injection) needs a classifier cheap enough to run over every byte. ilog

## 星数曲线

```mermaid
xychart-beta
    title "voyage-ai/ilogs 星数(近 7 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 12 --> 72
    line [17, 47, 55, 59, 62, 67, 67]
```

2026-12-17 17 → 2026-12-23 67（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ce6668dbc8d2` · [字段定义](../../DATASET.md)*
