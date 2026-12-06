# yasakani-dev/yasakani

⭐ 180 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/yasakani-dev/yasakani) · 组织维护

**单卡 Windows/Linux 本地 LLM 推理引擎，带浏览器聊天界面与 OpenAI 兼容 API**

面向 Windows/Linux PC 的本地推理引擎，运行 Qwen3.8-27B、Qwen4-35B-A3B 等模型，支持 4-bit RotG4 KV 缓存、双卡 TP=2 张量并行、2×V100 与 AMD RDNA 3/4 ROCm HIP 源码构建。通过 START.cmd/START.sh 启动零终端浏览器向导完成模型下载与自检，浏览器内支持对话分支、文件附件、代码编辑，并提供 http://127.0.0.1:8765/v1 的 OpenAI 兼容 API 接入外部工具。Windows 提供发行包，Linux/V100/HIP 需源码构建；速度数据仅在 RTX 5090 上实测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容 API（127.0.0.1:8765/v1）与结构化输出（json_object/json_schema、tool_choice）
- 4-bit RotG4 KV 缓存与 2-GPU TP=2（50/50 权重与 KV 拆分，P2P 与主机回退）
- 零终端浏览器安装向导与离线聊天工作区（分支、附件、代码编辑、Prometheus /metrics）
- NVIDIA RTX 30/40/50 与 V100（CUDA 12.x 源码）、AMD RDNA 3/4（ROCm HIP 源码）多后端

## 适用场景

- 在单张 RTX 显卡的 PC 上完全离线运行本地大模型
- 把本地模型通过 OpenAI 兼容 API 接入 Cursor、Claude Code 等编码工具
- 在双卡或 V100/AMD ROCm 环境下构建并运行量化模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: YASAKANI is a fast local inference engine that runs **Qwen3.8-27B** and **Qwen4-35B-A3B** (plus experimentally **Ink
> L57: * **Multi-GPU (`TP=2`), V100 & Linux**: Select one GPU with `--device N` (#20), or split **Qwen3.8-27B** / **Inklin

## 星数曲线

```mermaid
xychart-beta
    title "yasakani-dev/yasakani 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-06"]
    y-axis "stars" 165 --> 181
    line [166, 180]
```

2026-12-05 166 → 2026-12-06 180（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `2e65a3539afc` · [字段定义](../../DATASET.md)*
