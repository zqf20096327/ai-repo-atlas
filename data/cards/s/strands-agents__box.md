# strands-agents/box

⭐ 880 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/strands-agents/box) · [官网](https://strandsagents.com/box) · 组织维护

**在受控沙箱中运行 AI coding agent 的安全容器**

Strands Box 用 OS 级沙箱运行 Claude Code、Codex、Kiro CLI 等 coding agent：agent 的每条 shell 命令、网络请求和 MCP 工具调用先经过 Dogwood 默认拒绝策略检查，凭证以占位符注入、真实密钥保存在沙箱之外。以 CLI 形式分发（brew/脚本安装），底层引擎 Box Core 可独立运行或作为 Rust 库嵌入。当前为 preview，支持 Apple silicon macOS 15+ 与 Linux ARM64/x86-64。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OS 沙箱 + 默认拒绝 Dogwood 策略检查每次命令/网络/MCP 调用
- 凭证注入机制：密钥保存在沙箱外，agent 只见占位符
- Box Core 引擎可独立运行或嵌入 Rust 应用
- 策略规则可依赖 agent 已有行为（如每小时 60 次调用上限）

## 适用场景

- 在本机以放开权限模式运行 Claude Code，同时限制其文件与网络访问范围
- 保护本地密钥与仅监听 localhost 的服务不被 agent 触达
- 以 box.toml + policy.dw 在服务器/云端部署受控 agent 环境

## 场景标签

 · 领域:AI 安全/开发工具

## 证据(README 行号)

> L9:  Run coding agents like Claude Code in a sandbox, under a policy you control.
> L69: The agent runs in an OS sandbox inside the box. Its requests go to Box, which checks each one against your policy b
> L25: Underneath `box` is Box Core, an engine you can also use on its own. `box` itself is in

## 星数曲线

```mermaid
xychart-beta
    title "strands-agents/box 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 598 --> 905
    line [623, 632, 643, 653, 662, 683, 699, 707, 714, 726, 758, 827, 833, 841, 849, 852, 861, 860, 865, 867, 870, 872, 876, 877, 879, 880, 880]
```

2026-11-27 623 → 2026-12-26 880（+257）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `d76853ee46d7` · [字段定义](../../DATASET.md)*
