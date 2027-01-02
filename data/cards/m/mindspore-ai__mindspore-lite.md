# mindspore-ai/mindspore-lite

⭐ 15 · C++ · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/mindspore-ai/mindspore-lite) · 组织维护 · 中文 README

**面向开发者的端云一体轻量 AI 推理引擎**

MindSpore Lite 为不同硬件设备提供轻量级 AI 推理加速能力：支持将 MindSpore、ONNX、TF 等框架导出的模型转换为 .mindir（云端，适配昇腾与 X86/Arm CPU）或 .ms（端侧，适配麒麟 NPU 与 Arm CPU）格式，并提供 Python、C++、Java 三套 API 与对应用例。编译需通过选项或交叉编译工具链构建动态库/Python wheel 包。内置 NNACL 内核库，支持模型压缩、训练后量化及 Micro 极轻量部署方案。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 端云一体推理：统一 IR 实现设备与云端 AI 应用整合
- 支持 MindSpore/ONNX/TF 等框架模型转换为 .mindir/.ms 格式
- 提供 Python、C++、Java 三套推理 API
- MindSpore Lite Micro 面向手表耳机等极限环境的超轻量部署

## 适用场景

- 在华为昇腾卡与 X86/Arm 服务器上部署云端推理
- 将模型部署到手机与麒麟 NPU 等端侧设备
- 为智能手表、耳机等资源受限设备做微型推理部署

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: MindSpore Lite provides lightweight AI inference acceleration capabilities for different hardware devices, enabling 
> L27:  MindSpore Lite supports the conversion of models serialized from various AI frameworks such as MindSpore, ONNX, TF
> L35:  MindSpore Lite provides three APIs: Python, C++, and Java, and complete usage cases for the corresponding APIs:

## 星数曲线

```mermaid
xychart-beta
    title "mindspore-ai/mindspore-lite 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-02"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-03 14 → 2027-01-02 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9c6634860c72` · [字段定义](../../DATASET.md)*
