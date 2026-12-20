# bpx03/QEngine

⭐ 262 · Cuda · MIT · 推送 2026-12-19 · [GitHub](https://github.com/bpx03/QEngine) · 个人维护

**面向 RTX 3000/4000/5000 显卡的开源本地 LLM 推理引擎**

以 C++/CUDA 编写、以共享库形式构建的推理引擎，附带 Python 服务器处理 API、工具调用、结构化输出、调度与缓存。预置七个模型的调优 checkpoint（Qwen、DeepSeek、GLM、gpt-oss 等系列），下载后无需额外配置即可运行。一个服务器通过 OpenAI 与 Anthropic 兼容 API 提供服务，可与 Claude Code 等 agent 客户端配合。仅支持 NVIDIA RTX 3000/4000/5000 系列显卡，Windows 提供安装包（含本地聊天与控制面板，三个模型），其余模型目前仅限 Linux；DeepSeek/GLM 等模型需 3×24GB 显存并外加大容量主机内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 七个预调优模型 checkpoint，下载即可运行，无需额外设置
- 单一服务器提供 OpenAI 与 Anthropic 兼容 API，支持工具调用与结构化输出
- 支持多卡部署、混合副本、小显存模式、NVMe 读取专家权重等部署方式
- 提供 Docker 镜像（含 vision 变体）、监控面板与 Prometheus 指标

## 适用场景

- 在多张 RTX 3090/4090 上本地部署大模型并并发服务
- 用 Claude Code 等 agent 客户端连接本地模型
- 将自训练的 LoRA 适配器转换为可服务的 checkpoint

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: QEngine is an open-source (MIT) inference engine for seven models on NVIDIA RTX 3000, 4000 and 5000 series cards, w
> L16: **OpenAI-compatible** and an **Anthropic-compatible** API (it works with agent clients such as Claude Code). The
> L17: C++/CUDA engines are built as shared libraries; the Python server loads them and handles the API, tool calls,

## 星数曲线

```mermaid
xychart-beta
    title "bpx03/QEngine 星数(近 22 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 59 --> 280
    line [77, 78, 82, 85, 87, 89, 90, 91, 93, 107, 125, 158, 183, 193, 196, 201, 211, 218, 227, 249, 253, 262]
```

2026-11-21 77 → 2026-12-20 262（+185）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `0c43f590337a` · [字段定义](../../DATASET.md)*
