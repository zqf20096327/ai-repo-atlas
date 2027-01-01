# rnoro/tithon

⭐ 14 · TypeScript · MIT · 推送 2026-11-23 · [GitHub](https://github.com/rnoro/tithon) · [官网](https://rnoro.github.io/tithon/) · 个人维护

**面向 AI agent 的 Python notebook：纯文本单元格与持久内核**

Tithon 是一个 Python notebook 工具：notebook 文件为 percent 格式纯文本（# %% 单元格），输出存放在旁路 .tithon/ 目录而非文件内，模型读取时 token 量低于 .ipynb。架构上内核为标准 ipykernel 且与守护进程分离，守护进程可崩溃或升级而内核继续运行；重连客户端可取回断开期间的输出并继续流式接收。提供 pip 安装的 daemon+CLI 与 VS Code 扩展，支持 Remote-SSH/Tunnel，提供 .ipynb 导入导出。当前为 alpha 状态，仅支持 Linux/macOS（Windows 走 WSL）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- .pynb 为纯文本 percent 格式，agent 可用常规补丁工具编辑单元格
- 内核与守护进程分离，断开/崩溃后输出保留并继续流式
- tithon run FILE --cells N 仅重跑被编辑的单元格，保留已加载变量
- 提供 agent skill 安装（npx skills add rnoro/tithon）

## 适用场景

- 在远程 GPU 主机上启动长任务，换机器后继续查看内核输出
- 让 AI agent 以纯文本方式编辑并逐格重跑 notebook
- 通过 Git 提交 .tithon/ 目录与他人共享带输出的 notebook

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  The Python notebook built for AI agents. No JSON, no dead kernels.
> L28: ## Built for AI agents
> L129: - The kernel is standard `ipykernel`, started detached from the daemon, so the

## 星数曲线

```mermaid
xychart-beta
    title "rnoro/tithon 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-02 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `81836ce15989` · [字段定义](../../DATASET.md)*
