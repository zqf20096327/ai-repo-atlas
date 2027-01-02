# yasakani-dev/yasakani

⭐ 214 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/yasakani-dev/yasakani) · 组织维护

**单卡 PC 本地运行 Qwen/Gemma 等模型的推理引擎**

YASAKANI 是一个本地 LLM 推理引擎，在单张 NVIDIA RTX GPU 的 Windows/Linux PC 上运行 Qwen3.8-27B、Qwen4-35B-A3B，并实验性支持 Inkling-2 Mini 与 Gemma 4 31B，提供 10 个量化档位（12–32 GB VRAM 目标）。机制上采用 4-bit RotG4 KV 缓存、CUDA Graph、推测解码与可选动态 KV 页映射；通过浏览器向导完成零终端安装，内置聊天、对话分支、诊断面板与文件附件，并暴露 OpenAI 兼容 API（127.0.0.1:8765/v1）供外部工具接入。开发者仅在 RTX 5090 上实测，其他 GPU 不保证速度与兼容性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4-bit RotG4 KV 缓存与 12–32 GB VRAM 的 10 个量化档位
- 零终端浏览器安装向导与内置聊天/诊断 UI
- OpenAI 兼容 API，可接入 Cursor、Cline、Claude Code 等工具
- 支持 CUDA/ROCm HIP/Vulkan 后端与双 GPU TP=2 拆分

## 适用场景

- 在单张 RTX 显卡上离线运行并对话大模型
- 把本地模型作为 OpenAI 兼容后端接入代码编辑器助手
- 在浏览器中管理模型下载、切换与性能诊断

## 场景标签

`推理引擎` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: YASAKANI is a fast local inference engine that runs **Qwen3.8-27B** and **Qwen4-35B-A3B** (plus experimentally **Ink
> L51: * **Multi-GPU (`TP=2`), V100 & Linux**: Select one GPU with `--device N` (#20), or split **Qwen3.8-27B** / **Inklin

## 星数曲线

```mermaid
xychart-beta
    title "yasakani-dev/yasakani 星数(近 14 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-31", "2027-01-02"]
    y-axis "stars" 162 --> 218
    line [166, 180, 183, 194, 204, 207, 208, 209, 211, 213, 214, 213, 214, 214]
```

2026-12-05 166 → 2027-01-02 214（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `38790c582299` · [字段定义](../../DATASET.md)*
