# sonos/torch-to-nnef

⭐ 23 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/sonos/torch-to-nnef) · [官网](https://sonos.github.io/torch-to-nnef) · 组织维护

**将 PyTorch 模型导出为 NNEF 交换格式的 Python 工具**

torch_to_nnef 追踪任意 nn.Module（含量化模型、transformer、多模态 encoder+decoder），生成可移植的 NNEF 归档：图以人类可读文本保存，权重独立存文件，便于审计与调试序列化后的算子。主要支持目标是 SONOS 开发的推理引擎 tract，提供可选 check_io 步骤在导出时对比 tract 与 PyTorch 输出以验证一致性。通过 pip 安装，要求 PyTorch >= 1.10.0，支持 Linux 与 macOS；JIT 不可用时提供实验性 torch.export 前端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持任意 forward 输入输出为张量的 nn.Module 导出（CNN、transformer、量化模型）
- NNEF 图为人类可读文本，权重与图分离存放
- check_io 选项在导出时对比 tract 与 PyTorch 输出
- 支持动态轴、LLM、多模态与 NeMo ASR 模型导出教程

## 适用场景

- 把 PyTorch 模型导出为 NNEF 后在 tract 中运行
- 审计模型序列化结果，检查具体哪些算子被导出
- 导出量化或大语言模型用于推理部署

## 场景标签

 · 领域:深度学习/模型交换与推理

## 证据(README 行号)

> L5: Export any PyTorch model to NNEF, a simple and explicit neural network exchange format, in a way that is **auditable
> L7: `torch_to_nnef` traces a vanilla `nn.Module` (any internal tensor type, quantized models included) and produces a po

## 星数曲线

```mermaid
xychart-beta
    title "sonos/torch-to-nnef 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-29", "2026-12-21"]
    y-axis "stars" 21 --> 24
    line [23, 22, 23, 23]
```

2026-11-22 23 → 2026-12-21 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e95a5f4360bf` · [字段定义](../../DATASET.md)*
