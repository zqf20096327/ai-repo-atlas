# NotSujanSharma/gputty

⭐ 24 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/NotSujanSharma/gputty) · [官网](https://pypi.org/project/gputty/) · 个人维护

**在自己终端里直接获得 Colab/Kaggle GPU 远程 shell 的 CLI 工具**

gputty 是一个命令行工具，让用户在本地终端直接进入 Google Colab 与 Kaggle GPU 会话的远程 shell，无需浏览器或 SSH/ngrok 隧道。会话运行在远程机器的 tmux 中，断开重连后可回到同一 shell；支持 detach 快捷键，并提示配额消耗状态。还提供 gputty kaggle server 子命令输出远程 Jupyter 服务器 URL，供本地 JupyterLab 或 VS Code 连接，使内核运行在 Kaggle GPU 上。基于 Colab 官方扩展公开 API 与 Kaggle SDK API 实现，属非官方工具，接口变更可能导致失效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令进入 T4/L4/A100/TPU 机器的远程 shell
- shell 运行于远程 tmux，断线重连可恢复会话与输出
- 输出 Jupyter 服务器 URL，本地 JupyterLab/VS Code 可连 Kaggle 内核
- 基于 Colab 官方扩展 API 与 Kaggle SDK API 实现，凭据本地存储（mode 600）

## 适用场景

- 在本地终端直接 pip install、git clone 并在 Colab/Kaggle GPU 上训练
- 把 Kaggle GPU 作为远程 Jupyter 内核，在本地 JupyterLab/VS Code 中写代码
- 长时间训练任务在 tmux 中运行，断网后重连恢复

## 场景标签

 · 领域:开发工具/远程计算

## 证据(README 行号)

> L6: **A real terminal on Google Colab and Kaggle GPUs, from your own terminal.** Plus Kaggle GPUs as a
> L10: T4 / L4 / A100 / TPU machine, ready to `pip install`, `git clone` and train.
> L63: Kaggle has no VS Code extension, but every session runs a Jupyter server. `gputty kaggle server`

## 星数曲线

```mermaid
xychart-beta
    title "NotSujanSharma/gputty 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-28", "2026-12-29"]
    y-axis "stars" 9 --> 25
    line [10, 19, 22, 23, 24, 24]
```

2026-12-13 10 → 2026-12-29 24（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9e57fcb7db52` · [字段定义](../../DATASET.md)*
