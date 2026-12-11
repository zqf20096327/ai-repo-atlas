# scienceetonnante/nanogpt-jobs

⭐ 20 · Python · 推送 2026-11-16 · [GitHub](https://github.com/scienceetonnante/nanogpt-jobs) · 个人维护

**脚本与教程：花 1 美元在 Hugging Face GPU 上训练 NanoGPT 模型**

一组用于在 Hugging Face Jobs 上训练 51M 参数 GPT 模型的示例代码：train.py 在 TinyStories 数据集（200 万篇短故事）上训练，可在 Mac/NVIDIA GPU/CPU 上直接运行；run_on_hf.sh 将同一文件不改一行地提交到 A100 GPU，约 30 分钟完成，过程中将代码复制到 Hub 私有桶、输出写入桶持久化、后台运行并可通过 hf jobs 命令查看日志。该脚本不含项目特定内容，可复制到其他项目复用。需要 Hugging Face PRO 订阅或额度账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 51M 参数 GPT 在 TinyStories 数据集上训练，本地运行约 12 小时（M4 Pro）
- run_on_hf.sh 无需改动代码即可提交到 Hugging Face Jobs 的 A100，约 30 分钟
- 训练输出写入 Hub 桶持久化，任务结束后保留
- GPU flavor 无默认值，hf jobs hardware 可列出各 flavor 与价格

## 适用场景

- 本地没有 NVIDIA GPU 时把训练任务提交到按小时计费的云端 GPU
- 复用该脚本把其他 Python 训练文件跑在 Hugging Face GPU 上
- 用 sample.py 用训练好的模型生成故事文本

## 场景标签

`教程课程` `模型训练` · 领域:学习与行业

## 证据(README 行号)

> L3: `train.py` trains a GPT-style language model with 51M parameters on TinyStories, a collection of 2 million short sto
> L5: `run_on_hf.sh` runs the same file, unchanged, on an A100 GPU on Hugging Face Jobs. Your computer stays free, and the

## 星数曲线

```mermaid
xychart-beta
    title "scienceetonnante/nanogpt-jobs 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-10 20 → 2026-12-11 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `282c13077837` · [字段定义](../../DATASET.md)*
