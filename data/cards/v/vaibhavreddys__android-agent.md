# vaibhavreddys/android-agent

⭐ 3 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/vaibhavreddys/android-agent) · 个人维护

**给编码 agent 用的 Android UI 状态读取与操作工具**

通过 adb 将模拟器/USB/无线连接的 Android 设备转为结构化 JSON 状态输出，替代原始 uiautomator XML（README 称典型压缩 10–30×）。每个动作执行后重读 UI 返回新状态，元素引用 e1..eN 仅在当前屏有效。提供 CLI 与 MCP server（stdio，20 个工具），供 Claude/Cursor/Codex 等客户端将设备操作作为工具调用。依赖 Python 3.10+、PATH 中的 adb 及开启 USB 调试的设备；非测试框架，无视觉断言。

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

- 紧凑 JSON 状态输出，附 token 开销基准脚本 benchmarks/token_cost.py
- 每个动作后重读 UI 返回新状态，动作结果可验证
- MCP server 暴露 20 个工具并维持持久设备会话
- 本地运行，无遥测，仅与指定设备的 adb 通信

## 适用场景

- 让编码 agent 通过 MCP 驱动 Android 设备完成多步操作
- 为 agent 循环提供低 token 消耗的屏幕状态读取
- 编写带 expect 断言的多步设备操作流程 JSON
- 排查锁屏、空 dump、包切换等 agent 常见失败情形

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L10: **A state-aware Android UI harness for coding agents.** It turns a phone
> L12: state in, verified actions out — and an MCP server so Claude/Cursor/Codex can
> L161: ## MCP server (drive it from an agent)

## 星数曲线

```mermaid
xychart-beta
    title "vaibhavreddys/android-agent 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-19"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-19 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `e463b31e3af7` · [字段定义](../../DATASET.md)*
