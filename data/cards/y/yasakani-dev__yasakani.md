# yasakani-dev/yasakani

⭐ 204 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/yasakani-dev/yasakani) · 组织维护

**本地 LLM 推理引擎：单张 RTX 跑 Qwen/Gemma 模型并供工具接入**

面向 Windows/Linux PC 的本地推理引擎，支持在单张 NVIDIA RTX GPU 上运行 Qwen3.8-27B、Qwen4-35B-A3B 等模型（另实验性支持 Inkling-2 Mini 与 Gemma 4 31B）。提供零终端浏览器设置，用户可在浏览器中聊天、分支对话、附加文件、编辑代码，并完全离线运行；同时通过 OpenAI 兼容 API（127.0.0.1:8765/v1）与 Anthropic Messages API 供 Cursor、Cline 等工具接入。支持 4-bit RotG4 KV、2-GPU 张量并行、FP8 WMMA、条件激活转向等机制。开发者声明仅在 RTX 5090 上做过实体测试。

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

- 单张 NVIDIA RTX GPU 运行 27B/35B 级模型，支持 2-GPU TP=N 张量并行
- 浏览器 GUI：聊天、分支对话、诊断、附件与代码编辑，可完全离线
- OpenAI 兼容 API 与 Anthropic Messages API，供编码工具接入
- Windows CUDA 二进制与 Linux/V100/AMD ROCm HIP 源码构建路径

## 适用场景

- 在本地 PC 上完全离线运行大参数 LLM 进行对话
- 为 Cursor/Cline 等编码工具提供本地 OpenAI 兼容 API 后端
- 在 AMD ROCm 显卡上构建并运行本地推理引擎

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: YASAKANI is a fast local inference engine that runs **Qwen3.8-27B** and **Qwen4-35B-A3B** (plus experimentally **Ink
> L23:  * **Anthropic `/v1/messages`, OpenAI `/v1/responses`, `--seed`, `--steer` & `--suppress-tokens` (#54, #55, #57, #6

## 星数曲线

```mermaid
xychart-beta
    title "yasakani-dev/yasakani 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 163 --> 207
    line [166, 180, 183, 194, 204, 204]
```

2026-12-05 166 → 2026-12-11 204（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `eef1aac4ce95` · [字段定义](../../DATASET.md)*
