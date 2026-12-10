# FlashZ/adb-mcp

⭐ 11 · Python · MIT · 推送 2026-09-24 · [GitHub](https://github.com/FlashZ/adb-mcp) · 个人维护

**让 AI agent 通过 MCP 工具控制 Android 设备的 adb 封装服务器**

以 MCP 服务器形式封装 Android Debug Bridge，提供 90 个工具、分 9 组（设备、应用、输入、UI 自动化、日志、媒体、文件、网络、系统），供 Claude Code、Codex、Cursor 等 MCP 客户端的 agent 直接调用。所有工具返回结构化 JSON；通用 shell 默认关闭，需通过 ADB_MCP_ALLOW_SHELL 环境变量显式开启；破坏性工具带保护规则，shell 参数经 shlex.quote 加固。需要 Python ≥3.10 与本机 Android platform-tools。面向移动逆向工程、QA 自动化等 adb 任务场景。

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

- 90 个工具分 9 组，全部返回结构化 JSON
- 解析 uiautomator 视图层级，可按文本/resource-id 点按元素
- run_shell 默认关闭为 opt-in，参数注入加固
- 多设备感知：每工具可传 serial，支持 USB/网络/模拟器

## 适用场景

- 让 agent 自动化驱动 Android UI 做回归测试
- 移动应用逆向分析：抓日志、截屏、抓包路由到本地 shim
- agent 代为完成 adb 日常操作：装包、端口转发、文件传输

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **A comprehensive, structured-output MCP server around the Android Debug Bridge.**
> L5: Give an AI agent (Claude Code, or any MCP client) direct, first-class control of an
> L16: **90 tools** across 9 groups. Every tool returns structured JSON — never raw terminal text.

## 星数曲线

```mermaid
xychart-beta
    title "FlashZ/adb-mcp 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-07 10 → 2026-12-10 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `18dd91f983c6` · [字段定义](../../DATASET.md)*
