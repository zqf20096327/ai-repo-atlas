# yasakani-dev/yasakani

⭐ 208 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/yasakani-dev/yasakani) · 组织维护 · 中文 README

**在单张 RTX GPU 上本地运行 Qwen/Gemma 等模型的推理引擎**

面向 Windows/Linux PC 的本地 LLM 推理引擎，支持 Qwen3.8-27B、Qwen4-35B-A3B 及实验性 Inkling-2 Mini、Gemma 4 31B。提供浏览器 GUI（离线聊天、分支对话、诊断、文件附件、代码编辑）与 OpenAI 兼容 API（127.0.0.1:8765/v1），可接入编码工具。技术包括 4-bit RotG4 KV、Tensor 并行（TP=2）、host-RAM 专家卸载与多轮前缀缓存。Windows 提供 CUDA 构建，Linux 提供 ROCm HIP 源码构建；开发者声明仅在 RTX 5090 上实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API 与浏览器 GUI，支持完全离线运行
- 4-bit RotG4 KV 量化与 TP=2 双 GPU 张量并行
- host-RAM 专家层卸载、VRAM 缓存与 131K+ 上下文 prefill
- 多轮编码 agent 前缀缓存复用与条件激活引导（CAST）

## 适用场景

- 在本地 GPU 上离线运行 Qwen/Gemma 模型对话
- 为 Cursor/Cline/Claude Code 等编码工具提供本地模型后端
- 在 16 GB VRAM 消费级 GPU 上运行 27B-35B 级模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: YASAKANI is a fast local inference engine that runs **Qwen3.8-27B** and **Qwen4-35B-A3B** (plus experimentally **Ink
> L8:  * **Qwen4-35B-A3B 12 GB Opt-In Host-RAM Expert Offload, VRAM Cache & >131K Prefill Restoration (#75, #77, #78, #79,

## 星数曲线

```mermaid
xychart-beta
    title "yasakani-dev/yasakani 星数(近 8 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15"]
    y-axis "stars" 162 --> 212
    line [166, 180, 183, 194, 204, 207, 208, 208]
```

2026-12-05 166 → 2026-12-15 208（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `e6bcb7fc6783` · [字段定义](../../DATASET.md)*
