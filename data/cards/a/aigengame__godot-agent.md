# aigengame/godot-agent

⭐ 60 · Python · MIT · 推送 2026-11-02 · [GitHub](https://github.com/aigengame/godot-agent) · [官网](https://aigengame.xyz/) · 组织维护 · 中文 README

**让 AI 编码代理构建并验证 Godot 项目的自动化 CLI/MCP 工具**

gda 为 AI 编码代理、shell 脚本和 CI 提供 Godot 项目自动化：Headless 模式可创建场景/节点/脚本/资源、编译校验脚本、预检启动场景、导出构建；Live 模式通过按项目守护进程读取运行时状态、模拟输入、抓帧并采集日志与性能指标。所有命令以 --json 输出结构化结果，并支持 --schema 生成 MCP 工具面。要求 Python 3.13+ 与 Godot 4.6+ 二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Headless 与 Live 双模式覆盖构建与运行时验证
- CLI、Agent Skill、MCP 服务器三条接入路径共享同一操作面
- 结构化 --json 输出、类型化失败与超时限制，便于代理在沙箱运行
- 提供 Claude Code/Codex/Cursor 的 MCP 注册配置

## 适用场景

- 让编码代理自动创建 Godot 场景并通过校验
- CI 中无头验证 Godot 项目可编译可启动
- 运行中的游戏实时读取场景树、模拟输入、采样性能

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: **Build and verify Godot projects with AI coding agents, shell scripts, and CI.**
> L74: |Connect an AI coding agent|Use direct CLI execution, reusable Agent Skill guidance, or MCP tool discovery and call
> L286: `gda` is one Godot automation toolchain with three components and two complementary

## 星数曲线

```mermaid
xychart-beta
    title "aigengame/godot-agent 星数(近 7 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-23", "2026-11-30", "2026-12-05"]
    y-axis "stars" 53 --> 61
    line [55, 54, 57, 58, 59, 60, 60]
```

2026-11-02 55 → 2026-12-05 60（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `9b62d6a5d656` · [字段定义](../../DATASET.md)*
