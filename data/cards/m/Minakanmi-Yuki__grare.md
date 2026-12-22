# Minakanmi-Yuki/grare

⭐ 13 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Minakanmi-Yuki/grare) · [官网](https://arxiv.org/abs/2608.00946) · 组织维护

**给冻结 6-DoF 抓取检测器的候选抓取做即插即用重排序**

GraRe 是 AAAI 2027 论文的开源实现：在不修改检测器参数与候选集合的前提下，从候选属性、分层局部几何与物体上下文三类特征中经 Transformer 融合预测抓取质量，再与检测器置信度做 Score Fusion 输出最终排序。支持 GraspNet-Baseline、Scale-Balanced-Grasp、EconomicGrasp、HGGD、RNGNet 五个冻结检测器在 GraspNet-1Billion 上的训练、评估与单帧可视化 demo，提供 conda 安装、checkpoint 下载与特征数据复用；训练默认 batch size 2048，小 GPU 可调低。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- FiLM 条件化特征 + Transformer 质量预测 + Score Fusion 的重排序机制
- 兼容 5 个冻结检测器 × RealSense/Kinect 相机的配置
- 提供 grare-smoke 冒烟验证与官方 AP 评估流程
- 发布 checkpoint 与预处理特征，可经 grare-fetch 直接下载使用

## 适用场景

- 为已有 6-DoF 抓取检测器的输出候选重新排序
- 在 GraspNet-1Billion 上复现论文的重排序评估结果
- 机器人抓取研究中训练/微调抓取质量重排序模块
- 可视化对比检测器分数与重排序分数下的抓取位姿

## 场景标签

 · 领域:机器人学/3D 视觉

## 证据(README 行号)

> L26: parameters and grasp candidates unchanged. We propose GraRe, which estimates
> L31: the final ranking. Experiments on GraspNet-1Billion with five frozen detectors
> L43: through FiLM. (c) A Transformer fuses the three representations to predict

## 星数曲线

```mermaid
xychart-beta
    title "Minakanmi-Yuki/grare 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-18", "2026-12-19", "2026-12-22"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-04 10 → 2026-12-22 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `436591dc33f7` · [字段定义](../../DATASET.md)*
