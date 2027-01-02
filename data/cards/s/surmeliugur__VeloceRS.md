# surmeliugur/VeloceRS

⭐ 9 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/surmeliugur/VeloceRS) · [官网](https://github.com/surmeliugur/VeloceRS) · 个人维护

**纯 Rust 本地 LLM 编排器：低显存硬件上运行大模型并接入编码 Agent**

以纯 Rust 编写的本地 LLM 编排引擎：通过硬件与 NVMe 磁盘剖析（O_DIRECT 基准测试）、按挂载点保存最优块大小、应用级 LRU mmap 工作集预算与 OOM 自愈重试，使 12B–30B+ 参数模型可在 4 GB VRAM 级消费级硬件上运行。支持三种后端（内嵌 candle、托管 llama-server、托管 mistral.rs），提供 OpenAI 与 Anthropic 双协议本地 API 网关及 React WebUI 控制台，供 Claude Code、JCode、OpenCode、Hermes 等编码 Agent 接入。需从源码 cargo 编译构建，WebUI 需另行 pnpm 构建。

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

- NVMe 虚拟内存池：mmap 映射 .gguf/.safetensors/.uqff 权重分片，含 MoE 专家级切片
- 三种后端：内嵌 candle 单二进制、托管 llama-server、托管 mistral.rs，附 OOM 自愈重试
- OpenAI/Anthropic 双协议网关，SSE 流式输出与 tool_calling
- 硬件扫描与磁盘基准（scan/bench）生成硬件画像与内存分配计划

## 适用场景

- 在 4 GB 显存的笔记本 GPU 上运行 30B 级 MoE 编码模型
- 为本地编码 Agent（Claude Code/JCode/OpenCode）提供本地模型端点
- 评估 NVMe 磁盘带宽并据此规划模型权重内存分配

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: Run 12B–30B+ parameter models on consumer hardware (e.g., 4 GB VRAM + 32 GB RAM + Gen4 NVMe) by profiling real disk 
> L22: - **🤖 Dual-Protocol Coding Agent Bridge (`velocers serve`):** Concurrent OpenAI (`/v1/models`, `/v1/chat/completion
> L81: |**`--backend candle`** *(embedded single-binary)*|**No** — runs inside `velocers` (requires local `--weights` `.gg

## 星数曲线

```mermaid
xychart-beta
    title "surmeliugur/VeloceRS 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 4 --> 9
    line [5, 8, 8]
```

2026-12-30 5 → 2027-01-02 8（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `f16f83448419` · [字段定义](../../DATASET.md)*
