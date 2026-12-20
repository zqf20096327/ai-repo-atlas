# midokino/kuu-Strata-fork

⭐ 4 · C++ · MIT · 推送 2026-12-16 · [GitHub](https://github.com/midokino/kuu-Strata-fork) · 个人维护

**在12GB显卡+64GB内存Windows PC上本地运行DeepSeek-V4.1-Flash的Strata非官方分支**

Strata v0.2.12 的非官方分支，保留并调优其 DeepSeek-V4.1-Flash 引擎（src/dsv41），目标硬件为单张 12GB GPU 配 64GB RAM 的 Windows PC。通过环境变量形式的引擎改动（专家跳过、DSpark 起草器 VRAM 上限、CUDA graph 优化、AVX-512 VBMI 解码路径等）提升生成与 prompt 读取速度，并用 AIME 2026、GPQA Diamond、HumanEval+ 及 KL 散度记录质量变化。无预编译二进制与安装器，需从源码构建引擎并运行 serve/server.py，作者声明为无支持的个人项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 针对单张 12GB GPU + 64GB RAM 的 DeepSeek-V4.1-Flash 本地推理调优
- 实测速度数据：代码生成 36.4 tok/s，30K prompt 读取 729 tok/s
- 质量核查机制：GPQA Diamond、AIME 2026、HumanEval+ 及对 BF16 的 KL 散度对比
- 所有引擎改动为环境变量开关，默认关闭，按 General/Server/CUDA/Windows 分组

## 适用场景

- 在一台中端 Windows 游戏 PC 上本地运行 DeepSeek 大模型
- 参考单卡 64GB 内存配置下的量化模型推理调优方案
- 对比不同引擎改动对速度与基准得分的实测影响

## 场景标签

 · 领域:LLM 推理基础设施

## 证据(README 行号)

> L7: kuu-Strata is an unofficial fork of Strata **v0.2.12** that keeps the DeepSeek-V4.1-Flash engine
> L14: - **No binaries, no installer.** Build the engine from source (Building) and run `serve/server.py` from
> L117: - **CUDA (NVIDIA) only**: CUDA kernels and CUDA graphs. On HIP or Metal builds they do

## 星数曲线

```mermaid
xychart-beta
    title "midokino/kuu-Strata-fork 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-19", "2026-12-20"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-16 3 → 2026-12-20 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `b2d6620c5a11` · [字段定义](../../DATASET.md)*
