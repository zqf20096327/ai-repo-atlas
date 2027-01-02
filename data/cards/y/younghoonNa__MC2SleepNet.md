# younghoonNa/MC2SleepNet

⭐ 11 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/younghoonNa/MC2SleepNet) · [官网](https://huggingface.co/spaces/younghoonNa0223/MC2SleepNet) · 个人维护

**单通道 EEG 睡眠分期工具：一条命令输出整夜分期与低幅等图**

MC2SleepNet 是从单导联 EEG 自动进行睡眠分期（W/N1/N2/N3/REM）的模型实现，提供 PyTorch 训练代码、预训练权重与 NSRR 八个队列的基准结果。模型用 CNN 读原始信号、Transformer 读频谱图，经对比学习与跨掩码融合两个视角。pip 包内置 23 MB 权重，运行不需 PyTorch 与 GPU，读取 EDF 后逐 30 秒输出分期与概率。声明仅限研究用途，非医疗器械。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pip 包内置预训练权重，无需 PyTorch/GPU 即可对 EDF 分期
- 一个模型覆盖八个 NSRR 队列，并公开可复现的划分列表
- 浏览器 demo 本地运行，EDF 文件不上传
- 支持 ONNX Runtime 与 Hugging Face 权重下载

## 适用场景

- 对我手里的整夜 EDF 记录跑一遍自动睡眠分期
- 在同一测试划分上复现并比较各分期模型
- 在浏览器里快速查看一份记录的低幅等图

## 场景标签

`科研工具` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **Automatic sleep stage classification (sleep staging) from one EEG channel.** PyTorch code and trained weights for 
> L129: mc2sleepnet night.edf
> L132: That is all: the pretrained model is inside the package (23 MB), and neither PyTorch nor a GPU is needed. The comm

## 星数曲线

```mermaid
xychart-beta
    title "younghoonNa/MC2SleepNet 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-02"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-28 11 → 2027-01-02 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7f794afbfddd` · [字段定义](../../DATASET.md)*
