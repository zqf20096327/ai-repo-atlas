# ewhacc/tandem.cpp

⭐ 316 · C++ · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ewhacc/tandem.cpp) · 个人维护

**本地运行超显存/内存 MoE 模型的 llama.cpp fork**

llama.cpp 的独立 fork（MIT），面向单用户在本地运行超出显存与内存容量的 MoE 模型：常用专家驻留 VRAM，其余由 CPU 部分计算，放不进 RAM 的权重从 SSD 读取。提供 tandem-server（自动按 GPU/RAM/CPU 选择参数）与 tandem-run.py 启动器（Linux+NVIDIA，可下载模型），同时提供 llama-server，均暴露 OpenAI 兼容 API 与网页界面。限制：单用户、大于 RAM 的模型依赖 NVMe SSD，调优主要针对 NVIDIA 卡。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行超出 VRAM 与 RAM 的 MoE 模型，专家分层驻留 VRAM/CPU/SSD
- 兼容任何 llama.cpp 支持的 MoE 模型（GGUF 格式）
- 提供 OpenAI 兼容 API（/v1）与本地网页界面
- 支持 MTP/EAGLE3 草稿头，并附基准对比数据

## 适用场景

- 在单张消费级显卡加普通内存的 PC 上本地运行大型 MoE 模型
- 内存不足以装下整个模型时从 NVMe SSD 分层读取权重推理
- 需要本地 OpenAI 兼容 API 服务单个用户

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: tandem.cpp is a fork of llama.cpp that runs MoE models larger than your GPU, and larger
> L25: Both serve a web page and an OpenAI-compatible API at `http://127.0.0.1:8080` (API under `/v1`).

## 星数曲线

```mermaid
xychart-beta
    title "ewhacc/tandem.cpp 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 161 --> 330
    line [175, 176, 184, 187, 189, 190, 191, 193, 194, 196, 211, 238, 266, 275, 282, 287, 293, 294, 299, 302, 304, 306, 307, 313, 316, 316]
```

2026-12-03 175 → 2027-01-02 316（+141）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `92d47d49cce4` · [字段定义](../../DATASET.md)*
