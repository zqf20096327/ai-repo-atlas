# Aero-by-AI/demiurge

⭐ 104 · C++ · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Aero-by-AI/demiurge) · 个人维护

**从 SSD 直读、纯 CPU 运行 Qwen4-35B 的 C++ 推理调试引擎**

从零编写的 C++20 引擎，读取 GGUF 格式的 Qwen4-35B-A3B 权重，直接从 SSD 逐词读取所需权重、仅用 CPU 推理，最低可在 1 GB 内存下运行，数值与参考实现逐位一致。除推理外，模型的每个组件有地址与接口，支持运行中调试（查询单词由哪些头/专家产出）、热编辑（关断/替换组件，不写模型文件），并运行 Pulse Core 编写的电路，将对话编译为权重电路以脱离上下文保存记忆。面向想在内存不足的机器上运行 35B 模型及做模型内部研究的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 纯 CPU + SSD 直读推理，最低 1 GB 内存运行 35B 模型
- C++20 无依赖，与参考实现逐位一致（同文件 0 差异）
- 运行中调试与热编辑：定位单词对应的头/专家并可关断替换
- Pulse Core 电路支持对话编译为权重记忆，模型文件不被写入

## 适用场景

- 在没有显卡且内存不足的电脑上运行 35B 模型
- 查看某个词由哪些注意力头和专家产出并做消融
- 把长对话压缩为权重电路以释放上下文
- 为其他引擎提供逐层精确参考以排查差异

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: **Demiurge** is an engine in C++, written from zero, for the Qwen4 35B (a mixture of experts; 30 of its 40 layers a
> L12: It is not only an engine that answers. Every piece of the model has an address and a socket, and so it is also a **
> L97: - **To debug another engine.** Demiurge works beside the engine you already use (gufo, llama.cpp): it follows gufo'

## 星数曲线

```mermaid
xychart-beta
    title "Aero-by-AI/demiurge 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 16 --> 112
    line [24, 79, 104]
```

2026-12-30 24 → 2027-01-01 104（+80）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3c1daa4454d6` · [字段定义](../../DATASET.md)*
