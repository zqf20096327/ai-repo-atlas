# banyartibi/BetelgeuseRDNA2

⭐ 4 · C++ · MIT · 推送 2026-12-28 · [GitHub](https://github.com/banyartibi/BetelgeuseRDNA2) · 个人维护

**AMD RDNA2 显卡运行 Muse Glimmer 30B 的本地推理引擎分叉**

基于 llama.cpp 的 C++ 本地推理引擎 Betelgeuse 的 AMD 分叉，将 ROCm/HIP 移植到 RDNA2 显卡（参考卡 RX 6800 XT, gfx1030），运行 Muse Glimmer 1.5 30B 及其 DFlash-2 投机解码 drafter，支持最高 512K 上下文、OpenAI/Anthropic 兼容 API、工具调用与 Web 仪表盘。AMD 路径仅支持 Muse Glimmer 模型，Qwen4 与 Inkling 加速仅限 CUDA；单请求、纯文本，通过 ROCm Python wheels 免系统级 ROCm 安装，从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ROCm/HIP 移植使 Muse Glimmer 1.5 30B 在 RDNA2 显卡上运行，最高 512K 上下文
- DFlash-2 投机解码，RX 6800 XT 上实测 decode 38-143 tok/s
- 通过 ROCm 7 Python wheels 安装，不需要系统级 ROCm
- 提供 OpenAI/Anthropic 兼容 API、工具调用与本地仪表盘

## 适用场景

- 在 RX 6800 XT 等 RDNA2 显卡上本地运行 30B 大模型
- 为本地代码编辑 Agent 提供兼容 OpenAI 的推理接口
- 长上下文文本处理（本地 512K 上下文容量）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: > **BetelgeuseRDNA2: the AMD fork.** ROCm/HIP port for RDNA2 cards (reference: RX 6800 XT, gfx1030) that
> L23: Betelgeuse is a C++ inference engine based on llama.cpp, tuned to squeeze real throughput and very long context out
> L174: betelgeuse serve <model> # OpenAI-compatible server + dashboard on 127.0.0.1:8080

## 星数曲线

```mermaid
xychart-beta
    title "banyartibi/BetelgeuseRDNA2 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `88ced6f74b23` · [字段定义](../../DATASET.md)*
