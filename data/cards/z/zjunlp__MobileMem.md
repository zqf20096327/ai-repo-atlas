# zjunlp/MobileMem

⭐ 36 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/zjunlp/MobileMem) · [官网](https://zjunlp.github.io/MobileMem/) · 组织维护 · 中文 README

**移动端记忆系统评测基准与数据集（文本/多模态/结构三轨）**

MobileMem 是面向移动设备端记忆系统的基准评测框架，由浙江大学 zjunlp 团队等发布，附技术报告与 HuggingFace 数据集。数据集分三个互补轨道：text 轨提供长程用户-助手对话与移动应用事件的 QA 对，omni 轨包含截图、照片与对话的多模态交互数据，struct 轨为设备端应用的模拟结构化数据。README 未包含本仓库内的安装命令，评测指南指向外部 MemBase 仓库，错误分析推荐配套工具 MemTrace。MobileMem-Agent 论文已被 AAAI 2027 接收。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- text/omni/struct 三轨评测数据，覆盖文本、多模态与结构化模态
- 数据集托管于 HuggingFace，并提供 Dataset Explorer 可视化分支
- 附 KEME 数据合成管线，可复现数据构建过程
- 提供 MemTrace 工具用于记忆系统失败的可视化诊断

## 适用场景

- 评测移动端设备上记忆系统的长期记忆能力
- 复现 leaderboard 结果进行基准对比实验
- 从零重建移动交互数据合成管线

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: **MobileMem** is a comprehensive benchmarking framework for evaluating **on-device memory systems** in realistic mob
> L29: MobileMem contains three complementary tracks:
> L33: |**text**|Text|Long-horizon user–assistant conversations and structured mobile-app events for evaluating textual me

## 星数曲线

```mermaid
xychart-beta
    title "zjunlp/MobileMem 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-28", "2026-12-10", "2026-12-17", "2026-12-24"]
    y-axis "stars" 31 --> 37
    line [32, 33, 34, 35, 36, 36]
```

2026-11-25 32 → 2026-12-24 36（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `d9e19d2343ae` · [字段定义](../../DATASET.md)*
