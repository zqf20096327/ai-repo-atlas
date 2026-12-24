# flufy3d/MemKernel

⭐ 207 · C++ · MIT · 推送 2026-12-23 · [GitHub](https://github.com/flufy3d/MemKernel) · [官网](https://youtu.be/o7AsRiQhuhg) · 个人维护 · 中文 README

**为 LLM 智能体提供定长字节预算的记忆管理内核**

以 C++ 原生库实现的智能体记忆内核，将记忆类比为操作系统 MMU：固定的 5 区字节布局（默认 128 KB，可配置到 4 MB），每次状态转移校验 8 个物理不变量并提供快照/回滚。内置 Log-Det 粗检索、次模覆盖门控、Ring-0 信任分级（用户规则不被工具输出覆盖），使用 Qwen3-Embedding/Reranker-0.6B 做推理，零 PyTorch、零第三方运行库。README 给出 LoCoMo、LongMemEval、SWE-Bench-CL 基准数据，支持 Windows/Linux，可通过纯 C11 ABI 嵌入 C/C++/Python/Rust 宿主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 固定字节预算的记忆存储（32 KB–4 MB 可配置），快照/回滚机制
- 硬件级信任隔离：用户规则（U）不可被工具/子智能体输出（T/A）覆盖
- 原生 C++ 内核，零 PyTorch/数据库/第三方 DLL，llama.cpp 推理
- 提供 LoCoMo（77-78%）、LongMemEval（67.8%）与 SWE-Bench-CL 实测数据

## 适用场景

- 为长时间运行的编码智能体控制上下文成本与记忆衰减
- 在固定内存预算下保持对话中的精确事实（端口、路径、偏好）
- 防御智能体工具输出中的提示注入

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Memory as an operating system.** Fixed-byte memory for frontier LLM agents.
> L21: **So we stopped patching the model — and gave it an operating system.** **MemKernel** treats agent memory like an *
> L28: - **Native Windows + Linux First-Class C++ Core (`memkernel.dll` / `libmemkernel.so`) + `llama.cpp` Inference**:

## 星数曲线

```mermaid
xychart-beta
    title "flufy3d/MemKernel 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 39 --> 222
    line [54, 207]
```

2026-12-23 54 → 2026-12-24 207（+153）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a98ffb436812` · [字段定义](../../DATASET.md)*
