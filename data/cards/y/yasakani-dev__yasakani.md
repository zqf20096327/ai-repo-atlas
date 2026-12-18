# yasakani-dev/yasakani

⭐ 211 · Python · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/yasakani-dev/yasakani) · 组织维护

**面向个人开发者的本地 LLM 推理引擎，浏览器离线对话并提供 OpenAI 兼容 API**

YASAKANI 是一个本地推理引擎，在 Windows/Linux 单卡 NVIDIA RTX GPU 上运行 Qwen3.8-27B、Qwen4-35B-A3B 等模型（并实验性支持 Inkling-2 Mini、Gemma 4 31B），采用 4-bit RotG4 KV、DFlash2 解码与张量并行（TP=2）等机制。安装后经浏览器完成零终端配置，可离线对话、分支会话、运行诊断、附加文件与编辑代码；同时暴露 OpenAI 兼容 API（127.0.0.1:8765/v1）供编码工具接入。Windows 提供预编译 DLL，Linux/V100/AMD ROCm HIP 路径为源码构建。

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

- OpenAI 兼容 API（/v1），供 Cursor、Claude Code、Cline 等工具接入
- 支持 NVIDIA CUDA 与 AMD ROCm HIP（含 RDNA 4 gfx12 FP8 路径）及可选 Vulkan 1.3 后端
- 2-GPU 张量并行（TP=2）与 4-bit RotG4 KV、DFlash2 投机解码
- 浏览器离线 GUI：对话、分支、诊断、附加文件、代码编辑

## 适用场景

- 在没有网络的本地 PC 上离线运行 30B 级模型并对话
- 为本地编码代理（Cursor/Cline/Roo Code 等）提供 OpenAI 兼容推理后端
- 在 AMD RDNA 4/ROCm 环境下运行 Qwen4 模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: YASAKANI is a fast local inference engine that runs **Qwen3.8-27B** and **Qwen4-35B-A3B** (plus experimentally **Ink
> L21:  * **Streaming OpenCC Output Filter (#70) & Opt-In Vulkan 1.3 Qwen4 Source Backend (#71)**: Adds `--opencc` / `YASA

## 星数曲线

```mermaid
xychart-beta
    title "yasakani-dev/yasakani 星数(近 9 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18"]
    y-axis "stars" 162 --> 215
    line [166, 180, 183, 194, 204, 207, 208, 209, 211]
```

2026-12-05 166 → 2026-12-18 211（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `2e3f3b632af3` · [字段定义](../../DATASET.md)*
