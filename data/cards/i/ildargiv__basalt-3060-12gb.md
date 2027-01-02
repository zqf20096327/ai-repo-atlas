# ildargiv/basalt-3060-12gb

⭐ 44 · C++ · MIT · 推送 2026-12-11 · [GitHub](https://github.com/ildargiv/basalt-3060-12gb) · [官网](https://ildargiv.github.io/basalt-3060-12gb/) · 个人维护

**在单卡 RTX 3060 12GB 上本地运行 35B MoE 模型的 Basalt 分叉**

Basalt 推理引擎的 sm_86 分叉，面向单张 RTX 3060 12GB（Ampere）与 32GB 内存的 Windows 用户：提供原生 MSVC 构建脚本、GGUF→.basalt 转换脚本、单卡配置文件与基准数据。用 MTP drafter（spec 2）运行 Qwen4-35B-A3B Q4_K_M，解码时专家权重放于 VRAM+锁页 RAM，解码期不读 SSD。非官方构建，自建二进制慢于官方 .basalt 发布版；32K prefill 在 32GB 内存下可能触发 RAM 保护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MTP drafter（spec 2）解码 56.1/83.6/61.3 tok/s（conv/struct/prose）
- 解码期 0% 专家从 SSD 读取：VRAM 39% + RAM 61%
- Windows 原生构建脚本、Qwen4 转换器与单卡配置
- 社区 bench 矩阵收集不同 GPU/内存/spec 组合的实测数据

## 适用场景

- 在 12GB 显存的 Ampere 单卡上本地运行 35B MoE 模型
- Windows 下无 Linux 构建经验时从预编译 zip 快速部署
- 对比不同 GPU/RAM/spec 组合的本地推理吞吐

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L7: **Short answer:** this is a turnkey, MIT-licensed fork of the Basalt
> L17: - **Engine:** Basalt 0.6.2, self-built with MSVC 19.44 and CUDA 13.0.48 for `sm_86`.
> L133: **Probably not for you** if you have less than 32 GB RAM, need the llama.cpp/ollama ecosystem for

## 星数曲线

```mermaid
xychart-beta
    title "ildargiv/basalt-3060-12gb 星数(近 18 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 0 --> 48
    line [4, 9, 10, 16, 18, 24, 27, 30, 34, 35, 36, 37, 38, 39, 40, 42, 44, 44]
```

2026-12-06 4 → 2027-01-02 44（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c5760c8731f5` · [字段定义](../../DATASET.md)*
