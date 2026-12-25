# PuxHocDL/m-gpux

⭐ 20 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/PuxHocDL/m-gpux) · [官网](https://puxhocdl.github.io/m-gpux/) · 个人维护

**面向 Modal 用户的 GPU 工作流 CLI 与 VS Code 扩展**

m-gpux 将 Modal 的 Sandboxes、Functions、Volumes 等原语封装为 CLI 工作流：在 Modal、Kaggle、Colab 上运行 GPU 任务，支持 SSH/VS Code 远程开发、pause/resume 快照、多账号预算管理、Hugging Face 训练断点续跑，以及用 vLLM 将 HF 模型部署为 OpenAI 兼容端点。通过 pip 安装并驱动 Modal CLI，另提供 VS Code 扩展与本地 Web 仪表盘，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- dev box 支持快照/恢复与双向文件同步（pause/resume/sync）
- m-gpux serve deploy 以 vLLM 提供 OpenAI 兼容端点（API key、流式、指标）
- 多账号预算管理与 AUTO 账号选择（Kaggle→Colab→Modal 容量路由）
- 任务可在 CI 中经 GitHub Action 复现运行

## 适用场景

- 在 Modal/Kaggle/Colab 间调度短时 GPU 任务与长训练
- 为自己的 Hugging Face 模型部署推理服务
- 管理多个 Modal 账号的额度与开销
- 通过 SSH 或 VS Code 远程使用 GPU 开发环境

## 场景标签

 · 领域:云 GPU 基础设施/开发工具

## 证据(README 行号)

> L13: m-gpux runs small GPU jobs on Modal, Kaggle, or Colab and continues long Hugging Face training runs across a route 
> L49: m-gpux wraps Modal's primitives (Sandboxes, Functions, Servers, Volumes, named Images) into workflows that fit how 
> L54: - **Your own OpenAI-compatible endpoint** — `m-gpux serve deploy` puts any Hugging Face model behind vLLM with API 

## 星数曲线

```mermaid
xychart-beta
    title "PuxHocDL/m-gpux 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-15", "2026-12-25"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-26 19 → 2026-12-25 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c9a82eebe564` · [字段定义](../../DATASET.md)*
