# mattyspangler/AgentFlipper

⭐ 59 · Python · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/mattyspangler/AgentFlipper) · 个人维护

**让 AI agent 通过 MCP 控制与了解 Flipper Zero 的服务器**

一个 MCP 服务器，让 AI agent 读取并控制 Flipper Zero：将设备的能力、限制与可执行动作整合于一处，通过串口连接设备（默认 /dev/ttyACM0，可配置端口或按 USB ID 自动查找）。以 Python 包形式安装，提供 flipper-mcp 入口命令，跨 Linux/macOS/Windows 使用（设备名因平台而异）。README 未给出功能细节与示例命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 协议向 AI agent 暴露 Flipper Zero 的能力与操作
- 支持配置串口或按 USB ID 自动发现设备
- pip install -e . 安装，flipper-mcp 启动

## 适用场景

- 让 Claude Code 等agent 通过自然语言操作 Flipper Zero
- 为 agent 提供硬件设备状态的统一查询与控制入口

## 场景标签

 · 领域:AI agent 工具/硬件接口

## 证据(README 行号)

> L5: An MCP server for controlling a Flipper Zero from AI agents.
> L16: By default the server looks for `/dev/ttyACM0`. On Linux the Flipper is usually a

## 星数曲线

```mermaid
xychart-beta
    title "mattyspangler/AgentFlipper 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 57 --> 60
    line [58, 59, 59]
```

2026-12-26 58 → 2026-12-30 59（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `23a165f95821` · [字段定义](../../DATASET.md)*
