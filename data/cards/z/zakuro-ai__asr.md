# zakuro-ai/asr

⭐ 72 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/zakuro-ai/asr) · [官网](https://zakuro-ai.com/developers) · 组织维护

**英文/日文语音识别的 DeepSpeech2 PyTorch 训练与推理库**

用 PyTorch 实现的 DeepSpeech2 语音识别模型（英语/日语），训练流程由 Sakura runtime 驱动，支持混合精度、异步评估与异步原子检查点，全部配置集中在单一 YAML。预训练日语模型在 JSUT 测试集上提供 CER=34 的结果；附带的 time-to-performance 基准比较了 Sakura 运行时与同步循环在崩溃安全场景下的耗时差异。Python>=3.10，训练默认针对 CUDA 设备。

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

- DeepSpeech2（GRU 3x512）模型，支持 greedy/beam 解码
- Sakura runtime 提供异步评估、异步检查点与混合精度
- 检查点原子写入且可从最新滚动检查点恢复
- 提供 JSUT 数据集下载/准备与预训练日语模型评估

## 适用场景

- 训练英语/日语的 DeepSpeech2 语音识别模型
- 用预训练日语模型对 JSUT 测试集做 CER 评估
- 在崩溃安全需求下比较不同训练循环的耗时表现

## 场景标签

`语音识别` `模型训练` · 领域:感知与多模态

## 证据(README 行号)

> L15: DeepSpeech2 speech recognition (English / Japanese) in PyTorch, trained with the
> L100: python -m asr_deepspeech.trainers                         # train (Sakura runtime)

## 星数曲线

```mermaid
xychart-beta
    title "zakuro-ai/asr 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-10", "2027-01-02"]
    y-axis "stars" 71 --> 74
    line [73, 72, 72]
```

2026-12-03 73 → 2027-01-02 72（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0b57103d901c` · [字段定义](../../DATASET.md)*
