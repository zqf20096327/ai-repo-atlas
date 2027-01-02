# NamHuynh208/qwen3-8b-intel-npu-32k

⭐ 3 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/NamHuynh208/qwen3-8b-intel-npu-32k) · 个人维护

**让开发者在 Intel NPU/核显笔记本上本地运行 Qwen 并供 agent 调用**

面向 Intel Core Ultra 笔记本的本地 LLM 运行方案：在 NPU 上以 32K 上下文运行 Qwen3-8B（INT4/INT8 混合量化、NPU 前缀缓存、RoPE 修复、去拒答处理），核显上以 OpenVINO/speculative 方式运行 Qwen4-35B-A3B。提供 OpenAI 兼容 server.py，供 opencode 等 coding agent 接入，附基准数据、导出/评测脚本与失败尝试清单。需 Windows、NPU 驱动、32 GB 内存，首次编译约 15–20 分钟。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容服务器（/v1/chat/completions、SSE 流式、tool_call 解析）
- NPU 上 32K 上下文，前缀缓存使 agent 二轮首 token 从 ~110 s 降至 7–13 s
- NPU 可运行的 data-aware 量化（AWQ+SE，80% INT4 / 20% INT8）
- 附越南语生成质量基准与 RoPE 位置>2048 修复脚本

## 适用场景

- 在没有独显的 Intel 笔记本上跑本地模型驱动 coding agent
- 在 NPU 上以低功耗运行 32K 上下文的多轮对话服务
- 复现 OpenVINO 导出、量化与评测流程

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: Run Qwen3-8B fully on the **Intel Core Ultra NPU** ("Intel AI Boost") with OpenVINO GenAI. The repo includes an
> L6: OpenAI-compatible server that coding agents such as opencode can use. It was built and
> L77: |`server.py`|OpenAI-compatible server (`/v1/chat/completions`, SSE streaming, Qwen `<tool_call>` → `tool_calls`). T

## 星数曲线

```mermaid
xychart-beta
    title "NamHuynh208/qwen3-8b-intel-npu-32k 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `177295f57a01` · [字段定义](../../DATASET.md)*
