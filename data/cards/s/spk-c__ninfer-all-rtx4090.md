# spk-c/ninfer-all-rtx4090

⭐ 92 · C++ · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/spk-c/ninfer-all-rtx4090) · [官网](https://spk-c.github.io/ninfer-all-rtx4090/) · 个人维护

**在 RTX 4090 上本地运行 Qwen4-35B-A3B 的推理引擎**

面向 RTX 4090（SM89，24 GB）的 C++/CUDA 原生推理运行时，是 NInfer-all 的独立维护分支。提供 GGUF 格式转换、MTP 投机解码、可选 DFlash2、视觉输入、量化 KV 缓存与长上下文服务，并暴露 OpenAI 兼容的本地 API。支持 Windows/Linux、CUDA 12.9/13.4，通过 npm/PyPI 安装轻量启动器后下载校验过的原生二进制；发布说明中记录了基准测量范围与限制（如部分配置未经锁定卡独立验证）。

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

- Qwen4-35B-A3B 原生支持：GGUF 转换、MTP、DFlash2、视觉
- OpenAI 兼容本地 API（默认 127.0.0.1:8080/v1）
- npm/PyPI 启动器下载免编译的原生 SM89 构建
- 提供 RTX 4090 可选硬件解锁相关实验性内核开关（默认关闭）

## 适用场景

- 在一块 RTX 4090 上本地服务 Qwen4 大模型
- 为 Qwen Code 等 OpenAI 兼容客户端提供本地后端
- 需要长上下文（最高 204,800 位置）的本地推理部署

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L3: Native C++/CUDA inference for **Qwen4-35B-A3B on NVIDIA RTX 4090 (24 GB)**.
> L5: long-context serving and an OpenAI-compatible local API. An independently maintained
> L145: **No local compilation.** Install a lightweight launcher with npm or PyPI, then let it download the checksum-verif
> L191: ninfer-serve.exe .\Qwen4-35B-A3B-Heretic-V2-UD-IQ4_XS-MTP1207-Q5_K-DFlash2-Q8_0-Vision.ninfer --ngram-table .\Qwen

## 星数曲线

```mermaid
xychart-beta
    title "spk-c/ninfer-all-rtx4090 星数(近 16 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18"]
    y-axis "stars" 0 --> 100
    line [3, 4, 5, 6, 7, 8, 10, 11, 13, 78, 82, 86, 88, 89, 90, 92]
```

2026-11-27 3 → 2026-12-18 92（+89）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c96aaf27aa3c` · [字段定义](../../DATASET.md)*
