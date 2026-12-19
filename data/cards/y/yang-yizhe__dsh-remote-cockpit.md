# yang-yizhe/dsh-remote-cockpit

⭐ 11 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/yang-yizhe/dsh-remote-cockpit) · [官网](https://yang-yizhe.github.io/dsh-remote-cockpit/) · 个人维护 · 中文 README

**DSH 插件：SSH 远程服务器监控、任务与隧道管理**

面向 DeepSeek Harness 的插件，将远程算力操作集成进 DSH 界面：解析粘贴的 SSH 命令连接服务器，以 2.5 秒轮询展示 CPU/GPU 利用率、显存、温度、功耗等遥测图表；用 tmux/nohup 运行可重连的持久后台任务；提供按触发条件（成功/失败/定时/GPU 空闲）自动执行的 shell 与 prompt 步骤计划；支持 SFTP 文件浏览编辑与双向端口转发，并可自动发现 JupyterLab 后经本地隧道打开。需 DSH 0.3.0-rc.1 版本，凭据不入模型上下文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- CPU/GPU 全宽遥测图表，覆盖显存、温度、功耗、磁盘与容器 uptime
- tmux/nohup 持久任务，DSH 重启后可重新附着
- 计划步骤支持 after-success/定时/GPU 空闲等触发条件自动执行
- 双向端口转发与 JupyterLab 自动发现、本地隧道打开

## 适用场景

- 在 DSH 中监控远程 GPU 服务器的训练/推理负载
- 让长时间后台任务在 DSH 重启后继续可查可控
- 按 GPU 空闲条件自动触发远程脚本或 prompt 步骤
- 经隧道在 DSH 内直接打开远程 JupyterLab

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Remote compute cockpit for DeepSeek Harness (DSH): SSH servers, live GPU/CPU telemetry, durable jobs, prompt plans, 
> L45: Requirements: DeepSeek Harness `>=0.3.0-rc.1 <0.4.0`. No separate Node.js install is needed.

## 星数曲线

```mermaid
xychart-beta
    title "yang-yizhe/dsh-remote-cockpit 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-16 10 → 2026-12-19 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `de19b599d88d` · [字段定义](../../DATASET.md)*
