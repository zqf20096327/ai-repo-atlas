# erikcik/cad-print-lora

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/erikcik/cad-print-lora) · [官网](https://huggingface.co/collections/glasalab/cad-print-loras-for-qwen38-27b-dec-2026) · 个人维护

**给研究者验证 RL 评分器是否携带训练信号的 LoRA 适配器集**

围绕 Qwen3.8-27B 训练四个 rank-64 LoRA 适配器，任务是读取工程图纸并生成 CadQuery 建模代码。实验采用匹配对照设计：G 组训练数据来自评分器接受的答案，E 对照组来自被拒答案，其余条件相同；用 300 个新合成任务和 Ortho2CAD/BenchCAD 基准评估，附 95% 置信区间、逐项评分文件与标准库复现脚本。任务生成器、环境和训练数据未发布，仅提供适配器、评分器、合并脚本与统计结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个 LoRA 适配器（rank 64，每个 1.87 GB）托管在 Hugging Face
- 预注册协议、匹配对照设计与逐项评分数据 results/items.jsonl
- 标准库脚本 reproduce.py 复现 README 中全部置信区间
- 评分器 score_iou.py 以 B-rep 布尔运算计算体积 IoU，IoU≥0.95 判为接受

## 适用场景

- 研究评分器/奖励信号在 RL 环境中是否携带可迁移的训练信息
- 加载适配器做图纸到 CadQuery 代码生成实验
- 复现论文中的统计区间与逐项结果

## 场景标签

`代码生成` `微调` `强化学习` `科研工具` · 领域:编码与开发

## 证据(README 行号)

> L15: We trained four LoRA adapters on Qwen3.8-27B for one task: read an engineering drawing of a mechanical part and wri
> L28: - The protocol was committed before any result. Per-item scores and a standard-library script that reproduces every
> L44: Base Qwen3.8-27B: 8.0% accepted, Ortho2CAD 0.448, BenchCAD 0.176. Each adapter is a rank-64 LoRA

## 星数曲线

```mermaid
xychart-beta
    title "erikcik/cad-print-lora 星数(近 3 点)"
    x-axis ["2026-12-20", "2026-12-30", "2027-01-01"]
    y-axis "stars" 4 --> 16
    line [5, 15, 15]
```

2026-12-20 5 → 2027-01-01 15（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `6c51662a2d76` · [字段定义](../../DATASET.md)*
