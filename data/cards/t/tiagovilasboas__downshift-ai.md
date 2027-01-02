# tiagovilasboas/downshift-ai

⭐ 13 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/tiagovilasboas/downshift-ai) · [官网](https://downshift-ai.app/) · 个人维护

**为 Claude Code/Codex 等编码 agent 压缩命令输出、节省 token 的 CLI**

一个开源 Go 编写的 CLI 工具，针对 AI 编码 agent 在读取测试日志、构建输出时消耗大量上下文的问题：在 agent 读取前压缩受支持的命令输出（保留失败详情与退出码），并提供 retrieve 命令取回原始输出；同时按用户声明的策略为子 agent 路由到指定模型与 effort 等级。支持交互式配置向导写入 hooks、MCP、skills 与会话策略，可单独作为压缩器运行。产品状态为 beta，发布包覆盖 macOS/Linux arm64、amd64 与 Windows amd64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 压缩命令输出，202-fixture 基准减少 72.8% 字节，保留失败详情与退出码
- 按声明的策略为每个子 agent 应用所选模型与 effort
- 交互式配置向导，写入前展示并确认变更
- 单 Go 二进制，支持 Homebrew/install.sh/install.ps1 安装

## 适用场景

- 减少 Claude Code / Codex CLI 会话中的 token 消耗
- 为编码 agent 的子任务路由到不同模型以控制成本
- 查看 agent 会话的净 token 节省与验证报告

## 场景标签

 · 领域:AI 编码工具/上下文优化

## 证据(README 行号)

> L9: AI coding agents spend much of their context on test logs, build output and status dumps, and every subagent runs on
> L11: Works with coding harnesses including Claude Code and Codex CLI; integration capabilities and available models vary
> L39: Install a compatible release binary, choose your harness, review the proposed configuration, and verify the setup. 

## 星数曲线

```mermaid
xychart-beta
    title "tiagovilasboas/downshift-ai 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-31", "2027-01-02"]
    y-axis "stars" 7 --> 14
    line [8, 9, 10, 11, 13, 13]
```

2026-12-16 8 → 2027-01-02 13（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `14da9367f911` · [字段定义](../../DATASET.md)*
