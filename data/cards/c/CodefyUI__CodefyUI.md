# CodefyUI/CodefyUI

⭐ 21 · Python · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/CodefyUI/CodefyUI) · [官网](http://docs.codefyui.com/) · 个人维护 · 中文 README

**面向教学的浏览器端可视化深度学习节点式流水线构建器**

基于 React + FastAPI + PyTorch 的可视化工具：把 CNN/RNN/Transformer/RL 等节点拖拽连接成 DAG 并在浏览器中执行。内置 159 个节点、16 个类别，提供逐节点张量输出的 Teaching Inspector、预设模板、参数扫描（sweeps）、远程 GPU 工作机与 CLI 运行器。安装走一行脚本，前端预编译下载，终端用户无需 Node.js；GPU 构建由安装器自动检测 CUDA/ROCm/MPS，无 GPU 时回退 CPU wheel。文档另站提供英文与繁体中文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 159 个内置节点覆盖 16 个类别（含 LLM、Diffusion、VLA）
- Teaching Inspector 记录每节点输出并对比输入→输出张量差异
- 远程工作机（cdui agent start）与 sweeps 参数网格 API
- 安装器自动检测 GPU 并选择对应 PyTorch wheel（CUDA/ROCm/XPU/MPS/CPU）

## 适用场景

- 课堂上拖拽搭建 CNN 并逐步查看张量变化
- 直接运行 MNIST 等示例图完成训练流水线
- 把运行任务提交到局域网 GPU 服务器排队执行

## 场景标签

 · 领域:深度学习/教育工具

## 证据(README 行号)

> L6: A visual, node-based deep learning pipeline builder. Design CNN, RNN, Transformer, and RL architectures by dragging 
> L15: - **159 Built-in Nodes** across 16 categories (CNN, RNN, Transformer, RL, Data, Data Flow, Training, IO, Control, U
> L88: |`--gpu <choice>`|`CODEFYUI_GPU`|`auto` / `cu118` / `cu121` / `cu124` / `cu126` / `cu128` / `cu129` / `cu130` / `ro

## 星数曲线

```mermaid
xychart-beta
    title "CodefyUI/CodefyUI 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-06", "2026-12-22"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-23 20 → 2026-12-22 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `ae036770f9a9` · [字段定义](../../DATASET.md)*
