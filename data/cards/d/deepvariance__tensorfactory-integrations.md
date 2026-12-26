# deepvariance/tensorfactory-integrations

⭐ 15 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/deepvariance/tensorfactory-integrations) · [官网](https://tensorfactory.ai/docs/) · 组织维护

**一条命令把 TensorFactory 模型接入各编程 Agent 工具**

TensorFactory 通过 OpenAI 兼容端点提供 DeepSeek、Qwen、Kimi、GLM 等开源模型，本仓库提供连接该端点与本地编程工具的 tf CLI。安装脚本自动查找机器上的编程工具、完成登录并为每个工具写入 TensorFactory 模型配置，改动前备份文件，支持 doctor 检查修复与 uninstall 还原。另提供隔离 microVM 沙箱（内置 OpenCode、可限制出站流量、按小时计费）。支持 macOS/Linux（Windows 需 WSL/Git Bash），沙箱命令支持 Windows CI 测试。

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

- 一条命令查找并配置多个编程工具接入 TensorFactory 端点
- 配置文件改动前自动备份，支持 doctor 修复与 uninstall 还原
- 基于 microVM 的云沙箱，出站流量白名单控制且不保存用户 API key
- 提供 12 个编程 Agent 指南、10 个 SDK 与 6 个聊天应用指南

## 适用场景

- 为本地多个编程 Agent 工具批量配置模型接入
- 在隔离沙箱中运行代码审查等 Agent 任务
- 用 doctor 命令检查和修复工具配置状态

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  TensorFactory serves open models such as DeepSeek, Qwen, Kimi and GLM behind an OpenAI-compatible
> L11:  The setup command finds the coding tools on a computer, signs in, sets each one up, then shows their status
> L67: A sandbox is an isolated microVM with its own kernel and OpenCode inside, set up to use TensorFactory models.

## 星数曲线

```mermaid
xychart-beta
    title "deepvariance/tensorfactory-integrations 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-26"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-17 15 → 2026-12-26 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `6beec246ca84` · [字段定义](../../DATASET.md)*
