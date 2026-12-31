# HugoLopes45/pi-extensions

⭐ 8 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/HugoLopes45/pi-extensions) · [官网](https://pi.dev) · 个人维护

**Pi 编码 agent 的个人扩展集，各扩展可独立安装**

由 Hugo Lopes 为自身工作构建并维护的 Pi 编码 agent 扩展集合，共 5 个扩展，每个可单独通过 `pi install npm:` 安装。功能包括长会话上下文整理、用 Claude Pro/Max/Ultra 订阅替代 API key、运行中由第二个模型复核 agent 输出、LSP 代码导航与 DAP 调试会话配置（后两个尚未发布）。README 附 Pi 本体的 macOS/Windows/Linux 安装命令、扩展安装与 list/update/remove 管理流程，并提示扩展以完整系统权限运行的安全风险。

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

- 5 个扩展各自独立安装，使用 pi install npm: 命令
- pi-claude-pro 支持以 Claude Pro/Max/Ultra 订阅替代 API key
- pi-onlooker 在 agent 运行时由第二个模型复核其工作
- 提供 pi list/update/remove 扩展管理命令

## 适用场景

- 为 Pi 编码 agent 增加上下文管理或模型复核能力
- 用 Claude 订阅账户而非 API key 驱动 Pi
- 为 Pi 配置语言服务器与调试适配器会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Personal extensions for the Pi coding agent, built and maintained by Hugo Lopes for his own work. Each extension ins
> L12: |pi-claude-pro|Lets Pi use a Claude Pro, Max or Ultra plan instead of an API key.|`pi install npm:pi-claude-pro`|

## 星数曲线

```mermaid
xychart-beta
    title "HugoLopes45/pi-extensions 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-19", "2026-12-24", "2026-12-28", "2026-12-31"]
    y-axis "stars" 2 --> 9
    line [3, 5, 6, 7, 8, 8]
```

2026-12-04 3 → 2026-12-31 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `ff9310129c9d` · [字段定义](../../DATASET.md)*
