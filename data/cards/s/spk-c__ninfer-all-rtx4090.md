# spk-c/ninfer-all-rtx4090

⭐ 90 · C++ · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/spk-c/ninfer-all-rtx4090) · [官网](https://spk-c.github.io/ninfer-all-rtx4090/) · 个人维护

**RTX 4090 上原生运行 Qwen4-35B-A3B 的本地 LLM 推理引擎**

基于 C++/CUDA 的本地推理引擎，针对 NVIDIA RTX 4090（24 GB）提供 Qwen4-35B-A3B 的原生支持：GGUF/原生格式转换、MTP、可选 DFlash2 投机解码、视觉权重 overlay、INT8 KV 缓存与长上下文服务，并暴露 OpenAI 兼容的本地 API（默认绑定 127.0.0.1:8080）。通过 npm/PyPI/Docker/安装包分发预编译 SM89 构建，无需本地编译。README 附带锁定/解锁 GPU 与内核开关的基准数据及困惑度、代码功能测试等质量验证。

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

- RTX 4090（SM89）原生预编译构建，CUDA 12.9/13.4，Windows/Linux
- 支持 MTP、DFlash2 投机解码、vision overlay 与 INT8 KV 缓存
- OpenAI 兼容本地 API，兼容 Qwen Code 等客户端
- npm/PyPI/Docker/Scoop/Chocolatey/WinGet 多渠道分发，无需本地编译

## 适用场景

- 在单张 RTX 4090 上本地部署 Qwen4-35B-A3B 推理服务
- 通过 OpenAI 兼容端点为本地编码助手或客户端提供模型服务
- 需要长上下文（最高约 1M 位置）本地推理的场景

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Native C++/CUDA inference for **Qwen4-35B-A3B on NVIDIA RTX 4090 (24 GB)**.
> L5: long-context serving and an OpenAI-compatible local API. An independently maintained
> L131: **No local compilation.** Install a lightweight launcher with npm or PyPI, then let it download the checksum-verif

## 星数曲线

```mermaid
xychart-beta
    title "spk-c/ninfer-all-rtx4090 星数(近 16 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 0 --> 98
    line [3, 4, 5, 6, 7, 8, 10, 11, 13, 78, 82, 86, 88, 89, 90, 90]
```

2026-11-27 3 → 2026-12-15 90（+87）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `5b5fbd01bc16` · [字段定义](../../DATASET.md)*
