# LaRazaDelSol/AIEngineOnSmallUniMem

⭐ 63 · C++ · MIT · 推送 2026-12-18 · [GitHub](https://github.com/LaRazaDelSol/AIEngineOnSmallUniMem) · 个人维护

**在 PS5 Linux 上以 SSD 流式专家方式运行大模型的推理引擎**

面向 PS5（Linux）单机的流式推理引擎，用 C++20/GLSL 从零编写，通过 Vulkan compute 使用主机 GPU，把 MoE 模型的 24,576 个专家从 M.2 NVMe SSD 经 io_uring/O_DIRECT 流式读入显存槽池就地计算。提供 OpenAI/Anthropic 兼容 HTTP API 与仪表盘，支持四个模型家族（Qwen3.8-Flash-Next、Qwen4-35B-A3B、GLM-5.3-Flash、DeepSeek-V4.1-Flash）的切换。不包含也不解释 PS5 越狱，要求控制台已能引导 Linux；仅针对该机型设计。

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

- 专家流式零拷贝：io_uring READ_FIXED + hugetlb 页经 dma-buf 导入 Vulkan，约 12 GiB 作专家池
- OpenAI/Anthropic 兼容 HTTP API（:8081，流式/工具调用/thinking）与仪表盘聊天（:8080）
- 四个模型家族通过 models.json 注册表与 model_switch.sh 一键切换
- MTP 投机解码、跨层路由预测与 cache-aware routing

## 适用场景

- 在已有 Linux 引导的 PS5 上本地服务大模型 API
- 在 16 GB 统一内存设备上以 SSD 换入换出方式跑 100B 级 MoE
- 用兼容客户端接入该主机的流式对话服务

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: A streaming inference engine that runs **Qwen3.8-Flash-Next**, a 125B-parameter mixture-of-experts model, on a
> L7: Written from scratch in C++20 and GLSL for this one machine. No llama.cpp, no ROCm (the PS5 GPU, GFX1013, has no
> L22: |API|OpenAI- and Anthropic-compatible HTTP API on `:8081` (streaming, tool calls, thinking); dashboard and chat on 

## 星数曲线

```mermaid
xychart-beta
    title "LaRazaDelSol/AIEngineOnSmallUniMem 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 66
    line [16, 17, 19, 36, 41, 42, 48, 49, 50, 51, 53, 54, 55, 56, 58, 59, 60, 62, 62]
```

2026-12-04 16 → 2027-01-02 62（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `83f8283cf99c` · [字段定义](../../DATASET.md)*
