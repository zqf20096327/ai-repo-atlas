# spk-c/ninfer-all-rtx4090

⭐ 96 · C++ · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/spk-c/ninfer-all-rtx4090) · [官网](https://spk-c.github.io/ninfer-all-rtx4090/) · 个人维护

**面向 RTX 4090 的本地 LLM C++/CUDA 推理运行时**

原生 C++/CUDA 的本地 LLM 推理服务器，针对 RTX 4090（24 GB，SM89）提供 Qwen4-35B-A3B 与 Muse-Glimmer-1.5-30B 的支持，功能包括 DFlash2、MTP、视觉输入、量化 KV cache、约 200K 长上下文与 OpenAI 兼容 API。Windows/Linux 提供 CUDA 12.9/13.4 预编译包，通过 npm/PyPI 等安装器下载 checksum 校验的原生构建，无需本地编译；模型权重需另行下载。作为 NInfer-all 的独立维护 fork，附基准测试与方法说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一原生服务器运行 Qwen4 与 Muse-Glimmer 1.5，含 INT8 KV cache、图像输入、流式与工具调用
- DFlash2、MTP、量化 KV cache 与约 204,800 token 长上下文服务
- OpenAI 兼容本地 API；预编译 SM89 包免本地编译
- 提供 Windows/Linux CUDA 12.9/13.4 多渠道分发与 checksum 校验

## 适用场景

- 在单张 RTX 4090 上本地运行 Qwen4 / Muse-Glimmer 模型
- 搭建 OpenAI 兼容 API 的本地 LLM 服务
- 在 24 GB 显存内做长上下文推理服务
- 配合本地编码 agent 使用自托管推理后端

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: Native C++/CUDA inference for **Qwen4-35B-A3B and Muse-Glimmer-1.5-30B on NVIDIA RTX 4090 (24 GB)**.
> L5: long-context serving and an OpenAI-compatible local API. An independently maintained
> L166: **No local compilation.** Install a lightweight launcher with npm or PyPI, then let it download the checksum-verif

## 星数曲线

```mermaid
xychart-beta
    title "spk-c/ninfer-all-rtx4090 星数(近 20 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 0 --> 105
    line [3, 4, 5, 6, 7, 8, 10, 11, 13, 78, 82, 86, 88, 89, 90, 92, 93, 94, 96, 96]
```

2026-11-27 3 → 2026-12-25 96（+93）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4ab11d9442e1` · [字段定义](../../DATASET.md)*
