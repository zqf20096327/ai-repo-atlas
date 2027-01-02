# Altena-Works/Noesis-Halo

⭐ 9 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Altena-Works/Noesis-Halo) · 组织维护

**为冻结预训练 LLM 挂载严格 O(1) 内存与分层记忆的改造工具包**

PyTorch + C++17 实现的长上下文记忆架构与 retrofit 工具包：通过只读 hook 和标准 Cache 接口，为任意 Hugging Face 预训练 LLM（主干权重 0-bit 不变）附加 Strict Total-O(1) 内存，覆盖 5 层层级结构——原始 KV、相位对齐 RoPE 粗化金字塔、6+1 类型有界词典、episode gist 库与 O(1) 边界重建。README 附技术报告、严格 O(1) 规范文档、llama.cpp 集成与 30B INT4 改造模型包（Hugging Face / GGUF），并给出逐项不变量与验证摘要。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 主干权重 0-bit 不变，仅经只读 hook 与 Cache 接口干预，无需修改模型代码
- 五层层级记忆：原始 KV、粗化金字塔、类型化词典、gist 库、O(1) 重建
- KIVI 式混合 INT8 量化与固定容量 Host 块数组，禁止磁盘溢出
- 提供零依赖 C++17 核心与 llama.cpp 集成，及 30B INT4 改造模型（SafeTensors / Q4_K GGUF）

## 适用场景

- 给本地部署的预训练 LLM 在长上下文下保持固定内存占用
- 为 Qwen/Llama/Gemma-3 等现有模型免训练接入分层记忆能力
- 在 C++17 环境经 llama.cpp 集成运行改造后的推理

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L23: **Noesis-Halo** is a long-context memory architecture and retrofit toolkit that attaches **Strict Total-O(1) memory
> L29: - **Zero-Dependency C++17 Core & `llama.cpp` Integration**: `cpp/include/llama-noesis-halo.h` / `Altena-Works/llama

## 星数曲线

```mermaid
xychart-beta
    title "Altena-Works/Noesis-Halo 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 8 --> 10
    line [9, 9]
```

2027-01-01 9 → 2027-01-02 9（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `e2e83082ddd4` · [字段定义](../../DATASET.md)*
