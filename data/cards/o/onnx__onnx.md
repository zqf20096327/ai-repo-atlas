# onnx/onnx

⭐ 21,898 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/onnx/onnx) · [官网](https://onnx.ai/) · 组织维护

**给 AI 开发者的开放模型交换格式与计算图标准**

Open Neural Network Exchange（ONNX）定义 AI 模型的开源格式，覆盖深度学习与传统 ML，规定可扩展计算图模型、内置算子与标准数据类型，目前聚焦推理（scoring）能力。项目提供 Python 包，含形状与类型推断、图优化、opset 版本转换等图处理工具，并给出中间表示规范、算子文档与版本化原则。由社区以开放治理模式维护，设有 SIG 与工作组，包发布在 PyPI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.4 天,年发版 7,402 位贡献者
- 涨星:近 1 天 **+2**(自 20261016 起算)
- 安装:pypi 包 `onnx` 月下载 13,120,943

## 能力要点

- AI 模型的开源交换格式：可扩展计算图、内置算子与标准数据类型定义
- 提供中间表示规范、算子文档与版本化原则
- Python 工具：形状/类型推断、图优化、opset 版本转换
- abi3 兼容 wheel，一个二进制跨多个 Python 版本（3.12 起）

## 适用场景

- 在不同训练框架间交换和部署模型
- 查阅 ONNX 算子与中间表示规范以实现兼容工具
- 对 ONNX 计算图做形状推断、优化或 opset 转换

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: Open Neural Network Exchange (ONNX) is an open ecosystem that empowers AI developers
> L11: to choose the right tools as their project evolves. ONNX provides an open source format for AI models, both deep le
> L14: ONNX is widely supported and can be found in many frameworks, tools, and hardware. Enabling interoperability betwee

## 星数曲线

```mermaid
xychart-beta
    title "onnx/onnx 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 21785 --> 21908
    line [21795, 21802, 21809, 21812, 21820, 21826, 21830, 21836, 21838, 21843, 21845, 21853, 21855, 21859, 21861, 21860, 21866, 21869, 21873, 21875, 21874, 21876, 21877, 21883, 21893, 21895, 21898]
```

2026-12-03 21,795 → 2027-01-01 21,898（+103）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `9c5240e49c59` · [字段定义](../../DATASET.md)*
