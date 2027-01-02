# pasquale95/oh-my-pi-code

⭐ 12 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/pasquale95/oh-my-pi-code) · [官网](https://pasquale95.github.io/oh-my-pi-code/) · 个人维护

**在 VS Code 中承载 oh-my-pi 编码代理的聊天扩展**

把 oh-my-pi（omp）编码代理嵌入 VS Code/VSCodium 的扩展：在编辑器侧边以聊天面板运行 omp，可在会话中切换模型与提供商、调节 thinking 级别，审批工具执行请求，通过 @ 提及文件、# 提及 GitHub issue 注入上下文；支持多代理并排面板、子代理查看、侧边提问、会话恢复/分叉/分支及 omp 斜杠命令。会话与配置保存在 omp，与终端共享。依赖 VS Code 1.90+ 与已配置好的 omp CLI 19.4.9。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意时刻切换提供商与模型，支持 Auto 思考级别
- 工具执行审批与提问在聊天中确认
- 多聊天面板并行运行独立会话，子代理状态可见
- 容器模式：在 Docker 或 Podman 中运行 omp 及其工具

## 适用场景

- 在 VS Code 里用聊天方式驱动 omp 编码代理改代码
- 同一会话在终端与编辑器之间共享切换
- 并排开多个代理面板分别处理不同任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  The oh-my-pi coding agent, docked in VS Code. Any model, one chat, right next to your code.
> L27: I spend most of my day in VS Code, and Claude Code quickly became part of how I work. What I did not like was being
> L89: - The `omp` CLI, 19.4.9 recommended, with a model and provider already configured.

## 星数曲线

```mermaid
xychart-beta
    title "pasquale95/oh-my-pi-code 星数(近 11 点)"
    x-axis ["2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 13
    line [4, 5, 6, 7, 8, 9, 8, 9, 11, 12, 12]
```

2026-12-10 4 → 2027-01-02 12（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `3c9730fa5203` · [字段定义](../../DATASET.md)*
