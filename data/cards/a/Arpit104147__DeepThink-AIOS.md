# Arpit104147/DeepThink-AIOS

⭐ 10 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/Arpit104147/DeepThink-AIOS) · 个人维护

**全本地多智能体 AI 系统：推理、编程、预测、EDA 等专用管线**

以 FastAPI 后端与 React 前端构成的全本地多智能体系统，将用户请求路由到专用管线：软件工程、数学推导、时间序列预测、教材撰写、半导体 EDA/3D 版图与基准评测。模型经由 llama-cpp-python 加载 GGUF 量化权重（Phi-3.5、DeepSeek-R1 Distill、Qwen 等），配合 ChromaDB 记忆、双沙箱代码执行与 VRAM/RAM 动态换入换出。支持消费级硬件到 Kaggle 云 GPU（经 Cloudflare Tunnel 连接），AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多智能体路由到 6 类专用管线（编码/推理/预测/EDA/学习/搜索）
- GGUF 模型舰队本地加载，支持 Vulkan/CUDA/Metal/CPU 多后端
- 双沙箱代码验证与 SSRF/路径穿越防护等安全机制
- 11 套基准评测套件并行打分并导出 JSON 报告

## 适用场景

- 在无云端依赖的本地环境运行多智能体编码与数学推导
- 生成半导体工艺节点的可综合 Verilog 与 3D 版图可视化
- 对电池 SOH、金融、气象等时序做概率预测
- 在 Kaggle 笔记本上挂载远程 GPU 后端配合本地 UI 使用

## 场景标签

`多智能体` `编码 Agent` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L17: DeepThink AIOS is an **enterprise-grade, fully local multi-agent AI Operating System** that routes user queries acr
> L31: - **🎓 Master 2-Volume Study Engine (`🎓 Study`)** — Pedagogical textbook synthesis powered by **DeepSeek-R1**. Autho
> L54: |System Role|Model Name|HuggingFace Repo ID|GGUF Filename & Projector|Quants|

## 星数曲线

```mermaid
xychart-beta
    title "Arpit104147/DeepThink-AIOS 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `829b0edee993` · [字段定义](../../DATASET.md)*
