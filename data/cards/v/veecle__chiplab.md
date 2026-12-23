# veecle/chiplab

⭐ 19 · Nix · MIT · 推送 2026-12-14 · [GitHub](https://github.com/veecle/chiplab) · [官网](https://veecle.ai/) · 组织维护

**给 AI 编码 agent 提供虚拟芯片硬件的 MCP 服务**

Chiplab 是一个托管的 MCP 服务：AI 编码 agent 连接后可上传编译好的固件，在真实微控制器的虚拟实例上运行并回读 UART 输出。当前支持 STM32 与 Nordic 板卡，仓库按框架（bare-metal Rust、Embassy、Zephyr、FreeRTOS、ThreadX）提供各支持板卡的示例，板卡×框架矩阵见 supported-boards.md。接入方式为标准 mcpServers 配置，首次使用需浏览器登录，运行同步返回且受虚拟时间上限约束。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 托管 HTTP MCP 服务，agent 上传 ELF 固件→运行→回读 UART
- 支持 STM32 与 Nordic 板卡的虚拟实例
- 按 5 种框架提供现成示例（Rust/Zephyr/FreeRTOS/ThreadX 等）
- 提供 Claude Code/Codex/Cursor/VS Code 等客户端的接入配置

## 适用场景

- 没有开发板时在虚拟芯片上验证固件
- 让 AI agent 自动完成固件构建、上传与运行验证
- 按框架查找受支持板卡的现成固件示例

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: Chiplab is a hosted MCP service.
> L29: Chiplab is an HTTP MCP server at `https://chiplab.veecle.ai/mcp`.

## 星数曲线

```mermaid
xychart-beta
    title "veecle/chiplab 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-24 19 → 2026-12-23 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `28642c46b4c2` · [字段定义](../../DATASET.md)*
