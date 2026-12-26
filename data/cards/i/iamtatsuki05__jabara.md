# iamtatsuki05/jabara

⭐ 4 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/iamtatsuki05/jabara) · [官网](https://jabara.iamtatsuki05.com/) · 个人维护 · 中文 README

**给 LLM 训练者无损压缩权重与 optimizer 状态的 checkpoint 工具库**

面向保存大量 LLM 训练 checkpoint 的 Python 库：压缩模型权重与 optimizer state，默认按字节还原并逐块校验 CRC-32。提供 CLI（compress/verify/decompress，含 --dry-run/--keep）与 Python API（save_state/load_state），适配 PyTorch、Hugging Face Trainer 与 PyTorch Lightning。内置 8 种 codec（6 种无损、2 种有损，有损需显式开启），支持基线增量存档、分卷合并与 JSON/YAML/TOML 配置。README 指出存取耗时更长，且框架无法对 .jbr 存档做内存映射用于模型服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认无损，按字节还原并逐块校验 CRC-32
- 内置 6 种无损与 2 种有损 codec，支持基线增量与分卷
- CLI 与 Python API 双入口，兼容 HF Trainer / PyTorch Lightning
- 浏览器内可运行的 live demo 与基准结果

## 适用场景

- 多轮实验后批量压缩保存的 checkpoint 以节省磁盘
- 训练中断后恢复 optimizer state 继续训练
- 压缩保留的 checkpoint 供后续分析

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L16: Jabara compresses model weights and optimizer state so you can keep checkpoints for later analysis or resume traini
> L27: $ pip install "jabara[torch]"
> L70: For automatic saves during training, see Hugging Face Trainer or PyTorch Lightning.

## 星数曲线

```mermaid
xychart-beta
    title "iamtatsuki05/jabara 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-20 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2c0147ebd3f1` · [字段定义](../../DATASET.md)*
