# DevadathanBijunath/weak-devices-llm-training

⭐ 3 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/DevadathanBijunath/weak-devices-llm-training) · 个人维护

**衡量无 GPU 弱设备在去中心化 LLM 训练中作用的测量研究**

一项测量研究：作者搭建了运行于无 GPU 笔记本与未 root 的 Android 手机（经 USB/Tailscale）上的小型开放训练网络，衡量弱设备的四种参与方式（训练全模型、训练切片、用更强模型做数据标注、不参与）。关键机制包括 DiLoCo 式本地 SGD（每 50 步同步）、8-bit 带误差反馈的更新、三种合并规则及针对恶意/异常设备的更新检查。实验限于 0.8M 参数小模型与字符级 Shakespeare 数据集，论文尚在准备中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四种弱设备参与方式的实测比较（train/slice/teach/stay out）
- 外层动量（0.7）使 4 台弱设备组合超过单台强设备
- 1.9 MB 的 C 语言手机训练器，经 adb 运行、无需 root、42°C 自动暂停
- 针对坏设备的更新裁剪与方向检查（HMAC 挑战认证）

## 适用场景

- 评估自家低配设备是否值得加入志愿式分布式训练网络
- 复现弱设备更新方向与外层动量的实验结果
- 在 Android 手机上以 C 训练器参与 CPU 训练网络

## 场景标签

`模型训练` `微调` · 领域:训练与推理

## 证据(README 行号)

> L12: show that ordinary computers can work on one shared model. I ask a narrower question that matters for any such netw
> L15: I built a small, open training network that runs on GPU-less laptops and an **unrooted Android phone** over home in
> L110: A paper is in preparation. Next: a second dataset (TinyStories), energy per job on laptops and the phone, and

## 星数曲线

```mermaid
xychart-beta
    title "DevadathanBijunath/weak-devices-llm-training 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `06b42e340559` · [字段定义](../../DATASET.md)*
