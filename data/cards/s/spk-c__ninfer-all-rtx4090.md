# spk-c/ninfer-all-rtx4090

⭐ 94 · C++ · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/spk-c/ninfer-all-rtx4090) · [官网](https://spk-c.github.io/ninfer-all-rtx4090/) · 个人维护

**RTX 4090 上运行 Qwen4-35B 本地推理，提供 OpenAI 兼容 API**

面向 RTX 4090（24 GB）的 C++/CUDA 本地 LLM 推理引擎，为 NInfer-all 的独立维护分支，支持 Windows/Linux、SM89、CUDA 12.9/13.4，提供 GGUF 模型转换、MTP 与 DFlash2 投机解码、量化 KV cache、视觉权重流式加载与最长约 20 万 token 上下文；通过 ninfer-serve 暴露 OpenAI 兼容本地 API。提供 npm/PyPI 启动器下载校验过的预编译二进制、GHCR Docker 镜像及发布页归档。README 附带逐模型的吞吐基准与数值验证记录，并注明部分实验性开关与 Linux/锁定 GPU 场景尚未完全认证。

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

- 在 RTX 4090 24 GB 上原生支持 Qwen4-35B-A3B（GGUF 转换、MTP、DFlash2、视觉）
- OpenAI 兼容本地 API（http://127.0.0.1:8080/v1），兼容 Qwen Code 等客户端
- 多通道分发：npm/PyPI 启动器、GHCR Docker、Scoop/Chocolatey/WinGet、归档二进制
- 附带逐上下文长度的 prefill/decode 吞吐基准与数值验证记录

## 适用场景

- 在单张 RTX 4090 上本地运行 Qwen4-35B-A3B 做推理服务
- 为本地编码 agent 提供 OpenAI 兼容的模型端点
- 需要 200K 级长上下文的本地推理实验与吞吐测试

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Native C++/CUDA inference for **Qwen4-35B-A3B on NVIDIA RTX 4090 (24 GB)**.
> L5: long-context serving and an OpenAI-compatible local API. An independently maintained
> L205: Qwen Code and other OpenAI-compatible clients use **http://127.0.0.1:8080/v1**,

## 星数曲线

```mermaid
xychart-beta
    title "spk-c/ninfer-all-rtx4090 星数(近 19 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 0 --> 103
    line [3, 4, 5, 6, 7, 8, 10, 11, 13, 78, 82, 86, 88, 89, 90, 92, 93, 94, 94]
```

2026-11-27 3 → 2026-12-23 94（+91）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `8361570cbe38` · [字段定义](../../DATASET.md)*
