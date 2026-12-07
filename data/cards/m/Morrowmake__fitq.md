# Morrowmake/fitq

⭐ 41 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/Morrowmake/fitq) · 组织维护

**面向大模型权重的开放量化格式规范及参考解码器**

FITQ 是面向稠密与 MoE 大语言模型的开放权重格式规范（CC BY 4.0），仓库包含完整的二进制容器规范、C99 规范参考解码器、独立的 Python+NumPy 读取器及二进制一致性测试向量。格式支持 2.0–6.0 bpw 的 trellis 编码与 INT8 输出，携带 SHA-256 校验与签名。快速开始仅需 Python 3.10+、C99 编译器与 numpy，用于验证规范实现。模型量化转换器尚未发布，推理内核硬件覆盖处于早期阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 开放格式规范 + C99/Python 双参考解码器 + 19 条一致性测试向量
- t2–t6 七种 trellis 码型，2.0–6.0 bpw 细粒度混合精度
- 直接解包为 INT8，配合 Hadamard 旋转，支持多种存储类型
- 文件自带 SHA-256 摘要、签名与 tokenizer/config 完整性校验

## 适用场景

- 为推理引擎实现 .fitq 格式的读取与解码
- 用一致性向量验证第三方 FITQ 实现的正确性
- 研究低比特 trellis 量化格式的编码结构

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L12: **FITQ** is an open, engine-agnostic, hardware-portable weight format for large dense and Mixture-of-Experts (MoE) 
> L14: This repository contains the complete, standalone **FITQ** format specification, a normative C99 reference decoder 

## 星数曲线

```mermaid
xychart-beta
    title "Morrowmake/fitq 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 18 --> 43
    line [20, 35, 38, 41]
```

2026-12-04 20 → 2026-12-07 41（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `da18ee15ed0d` · [字段定义](../../DATASET.md)*
