# flufy3d/MemKernel

⭐ 362 · C++ · MIT · 推送 2026-12-28 · [GitHub](https://github.com/flufy3d/MemKernel) · [官网](https://youtu.be/o7AsRiQhuhg) · 个人维护 · 中文 README

**给 AI Agent 的 128 KB 固定大小记忆库，大幅降低输入 Token**

用 C++ 实现的 Agent 长期记忆内核：以固定字节预算（32 KB–4 MB，默认 128 KB）的语义分页存储替代不断增长的聊天历史，通过 Log-Det 检索、子模态覆盖门控与信任环（U>T>A）隔离机制，在保持回答分数的同时将提示 Token 降低约 95–98.6%。无需数据库和 PyTorch，以 memkernel.dll / libmemkernel.so 与 C11 ABI 头文件形式嵌入宿主程序，内置 OpenAI 兼容 HTTP/SSE 客户端与 Qwen3-0.6B 嵌入/重排推理。README 未给出安装命令细节， benchmarks 为作者自测结果。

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

- 固定字节预算记忆存储，32 KB 至 4 MB 可配置
- 信任环隔离：用户规则不可被工具输出覆盖
- 纯 C++ 实现，零 PyTorch、零第三方运行时 DLL 依赖
- LoCoMo / LongMemEval-S / SWE-Bench-CL 自测基准结果公开

## 适用场景

- 为长期对话 Agent 提供跨会话记忆
- 降低长对话场景下的 LLM 输入 Token 开销
- 在 C++/Python/Rust 宿主程序中嵌入 Agent 记忆能力
- 防止提示注入与工具输出污染用户规则

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L29: It is written in C++, needs no database and no PyTorch, and runs on Windows and Linux, on CPU or an NVIDIA GPU. It 
> L47: `memkernel serve` and the plugin in `integrations/dsh` give DeepSeek Harness (`dsh`) a long-term memory per project
> L61: **So we stopped patching the model — and gave it an operating system.** **MemKernel** treats agent memory like an *

## 星数曲线

```mermaid
xychart-beta
    title "flufy3d/MemKernel 星数(近 10 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 24 --> 390
    line [54, 207, 240, 257, 267, 306, 352, 357, 360, 360]
```

2026-12-23 54 → 2027-01-02 360（+306）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e0b8d2243bc3` · [字段定义](../../DATASET.md)*
