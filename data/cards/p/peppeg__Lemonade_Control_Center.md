# peppeg/Lemonade_Control_Center

⭐ 23 · Python · Apache-2.0 · 推送 2026-11-23 · [GitHub](https://github.com/peppeg/Lemonade_Control_Center) · 个人维护

**面向 Linux 推理服务器运维者的 Lemonade 图形化运维控制台**

LCC 是一个独立、非官方的浏览器端运维控制台，用于管理和监控运行在 Linux 上的 Lemonade 推理服务。它不提供聊天界面，定位为运维层：模型下载/加载/卸载、运行时配置与 Workflow Profiles、冒烟测试与 Run Evidence 记录、TTFT 与吞吐等日志统计、主机内存/GPU/进程监控、诊断报告与支持包导出，以及跨模型/配置组合的 Bench Lab 对比。默认绑定 127.0.0.1，远程访问需 SSH 隧道或显式配置绑定地址与认证。Bench Lab 自述为早期原型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 模型下载、加载/卸载、配置档案（Workflow Profiles）与高级参数校验
- Smoke Test 与 Run Evidence 保存可检视的时延/吞吐/内存/日志证据，支持 JSON/Markdown 导出
- 监控 Linux 主机 RAM/GPU/温度/llama-server 进程与 systemd 服务状态
- Guided Hugging Face Intake 展示 GGUF 变体与内存估算并交由 Lemonade 拉取

## 适用场景

- 通过 SSH 隧道远程运维无显示器的 Linux 推理服务器
- 为本地 AI 工具与 coding agent 的后端 Lemonade 做监控与诊断
- 对同一工作流在不同模型/配置组合下做基准对比
- 为新用户屏蔽 CLI 命令与参数，引导完成模型加载与验证

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L12: LCC is an unofficial guided operator console for Lemonade. It is not a replacement for the official Lemonade Web UI
> L18: LCC is that place: a local graphical operator console for Lemonade.
> L26: LCC exists for a different workflow: operating Lemonade as the backend for local AI tools, coding agents, and Linux

## 星数曲线

```mermaid
xychart-beta
    title "peppeg/Lemonade_Control_Center 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-24 23 → 2026-12-23 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `10d5f1beb091` · [字段定义](../../DATASET.md)*
