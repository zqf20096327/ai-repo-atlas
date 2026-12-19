# LaRazaDelSol/AIEngineOnSmallUniMem

⭐ 51 · C++ · MIT · 推送 2026-12-11 · [GitHub](https://github.com/LaRazaDelSol/AIEngineOnSmallUniMem) · 个人维护

**在 PS5 Linux 上以 SSD 流式运行百亿级参数 LLM 的推理引擎**

用 C++20 与 GLSL 从零编写的流式推理引擎，目标平台限定为刷 Linux 的 PS5 主机（16 GB 统一内存 + GFX1013 GPU 的 Vulkan 计算 + M.2 NVMe SSD）。核心机制：EXL3 量化专家从 SSD 经 io_uring/O_DIRECT 零拷贝流入 GPU 就地读取、逐 token 单命令缓冲、路由预测提前读、MTP 投机解码与 cache-aware 路由。提供 OpenAI/Anthropic 兼容 API（:8081）与聊天仪表盘（:8080），支持 Qwen3.8/Qwen4/GLM/DeepSeek 四个模型引擎，README 明确不包含 PS5 越狱说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Qwen3.8 125B MoE 在 PS5 上实现 49-57 tok/s 解码、262k 上下文
- io_uring + dma-buf 零拷贝将 24,576 个专家从 SSD 流式送入 GPU 槽池
- 提供 OpenAI/Anthropic 兼容 HTTP API 与仪表盘，systemd 开机自启
- 四个引擎分支（Qwen3.8/Qwen4-35B/GLM-5.3-Flash/DeepSeek-V4.1）脚本切换

## 适用场景

- 在不改装 PC 的情况下把旧 PS5 变成本地 LLM 推理服务器
- 研究 16 GB 统一内存 + SSD 流式推理的极限与瓶颈
- 通过 OpenAI 兼容 API 给局域网内客户端提供本地模型服务

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: A streaming inference engine that runs **Qwen3.8-Flash-Next**, a 125B-parameter mixture-of-experts model, on a
> L22: |API|OpenAI- and Anthropic-compatible HTTP API on `:8081` (streaming, tool calls, thinking); dashboard and chat on 
> L7: Written from scratch in C++20 and GLSL for this one machine. No llama.cpp, no ROCm (the PS5 GPU, GFX1013, has no

## 星数曲线

```mermaid
xychart-beta
    title "LaRazaDelSol/AIEngineOnSmallUniMem 星数(近 12 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 11 --> 54
    line [14, 15, 16, 17, 19, 36, 41, 42, 48, 49, 50, 51]
```

2026-11-20 14 → 2026-12-19 51（+37）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `87c42b3aab5c` · [字段定义](../../DATASET.md)*
