# NotSujanSharma/gputty

⭐ 23 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/NotSujanSharma/gputty) · [官网](https://pypi.org/project/gputty/) · 个人维护

**在自己终端里获得 Colab/Kaggle GPU 真实 shell 的 CLI 工具**

一个 Python CLI 工具，将 Google Colab 和 Kaggle 的 GPU/TPU 会话接入用户本地终端：一条命令在远端机器上获得交互式 shell，可执行 pip install、git clone 与训练任务。Colab 后端走官方扩展同款公开 API（OAuth PKCE + websocket TTY），shell 存活于 tmux；Kaggle 后端通过内核 websocket 中转 bash PTY，并可把会话作为远程 Jupyter 服务器供本地 JupyterLab 或 VS Code 使用。凭证存于本机，README 声明为非官方工具，上游接口变更可能失效。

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

- 一条命令在 Colab/Kaggle 会话中获得真实终端 shell，经 SSH 风格 detach
- Kaggle 会话可作远程 Jupyter 服务器，供本地 JupyterLab/VS Code 连接
- Colab shell 运行在 tmux 中，断开重连后仍在
- 凭证与会话 URL 保存在本机 ~/.config/gputty/（权限 600）

## 适用场景

- 在 Colab/Kaggle 免费配额的 GPU 上跑训练脚本而不用浏览器 notebook
- 用本地编辑器连接 Kaggle GPU 跑 Jupyter 内核
- 长时间任务detach后通过 tmux/nohup 保持运行

## 场景标签

 · 领域:开发工具/远程 GPU 接入

## 证据(README 行号)

> L6: **A real terminal on Google Colab and Kaggle GPUs, from your own terminal.** Plus Kaggle GPUs as a
> L87: **Colab** uses the same public API as Google's official

## 星数曲线

```mermaid
xychart-beta
    title "NotSujanSharma/gputty 星数(近 5 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-19"]
    y-axis "stars" 9 --> 24
    line [10, 19, 22, 23, 23]
```

2026-12-13 10 → 2026-12-19 23（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `024cba96b447` · [字段定义](../../DATASET.md)*
