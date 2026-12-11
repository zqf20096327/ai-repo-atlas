# BBuf/RWKV-World-HF-Tokenizer

⭐ 34 · Python · 推送 2026-12-09 · [GitHub](https://github.com/BBuf/RWKV-World-HF-Tokenizer) · 个人维护

**RWKV World 词表的 Hugging Face tokenizer 适配与转换示例**

将 RWKV World 词表适配到 Hugging Face tokenizer 接口，保留 BlinkDL RWKV World 模型的 checkpoint 转换脚本、模型包装器与 CPU/GPU 推理示例。使用方式：本地加载检入的 tokenizer 文件（Transformers 4.40.2），或用 RWKV5 转换脚本下载 3B checkpoint 并导出为 HF 格式（需 PyTorch 与 Hugging Face Hub）；另含 RWKV4 169M 的 LAMBADA 对比评估记录（各 5,153 条样本）。README 声明该仓库作为参考存档维护。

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

- RWKV World 词表适配 Hugging Face AutoTokenizer 接口，仅加载本地文件即可编码
- 提供 RWKV5 World 3B checkpoint 到 HF 格式的转换脚本（bash scripts/convert_rwkv5_world_model_to_hf.sh）
- 包含 CPU 与 GPU 加载转换后模型进行生成的示例
- 记录 RWKV4 World 169M 原始 checkpoint 与 HF 实现的 LAMBADA 对比（各 5,153 条）

## 适用场景

- 在 Transformers 生态中直接使用 RWKV World tokenizer 编码文本
- 将 BlinkDL 的 RWKV World checkpoint 转换为 Hugging Face 模型格式
- 对比 RWKV4 原始 checkpoint 与 HF 实现的 LAMBADA 评估结果

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: This repository adapts the RWKV World vocabulary to the Hugging Face tokenizer interface. It also preserves checkpoi
> L19: 2. Set the custom model class mappings in the exported `config.json` as shown in the conversion walkthrough. The CP

## 星数曲线

```mermaid
xychart-beta
    title "BBuf/RWKV-World-HF-Tokenizer 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-12-10 34 → 2026-12-11 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `ba109fe6aaa8` · [字段定义](../../DATASET.md)*
