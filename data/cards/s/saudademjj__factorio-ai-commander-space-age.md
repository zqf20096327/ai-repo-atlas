# saudademjj/factorio-ai-commander-space-age

⭐ 3 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/saudademjj/factorio-ai-commander-space-age) · [官网](https://github.com/saudademjj/factorio-ai-commander-space-age/wiki) · 个人维护 · 中文 README

**为 Factorio 2.1/Space Age 玩家提供 AI 工程师队友，自动规划并建造工厂**

用 Rust 编写的 Factorio 2.1 与 Space Age 游戏内 AI 工程师：通过 @ai 聊天指令或 MCP 客户端下达目标，由线性程序求解配方比例、A* 逐格规划传送带，再以合法角色或幽灵蓝图方式建造，不用控制台作弊。组件包括 fai/fai-mcp 等原生二进制和 factorio_ai_bridge Lua mod，无需额外运行时；RCON 默认仅绑定 127.0.0.1 并随机密码，支持 7 个 LLM provider 与 token 限额。源码构建需 Rust、CMake 与 C++ 编译器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 HiGHS 线性程序求解配方比例，A* 逐格规划传送带路由
- fai-mcp 暴露 15 个 MCP 工具，覆盖读态、规划与执行三类
- 兼容 Claude Code、Cursor、VS Code、Windsurf 等 MCP 客户端
- 支持 7 个 LLM provider 与 OpenAI 兼容自定义端点，带每日/会话 token 限额

## 适用场景

- 在游戏聊天中下达 @ai 目标，让 AI 工程师自动建厂
- 通过 MCP 客户端远程观察基地状态并下发生产、太空平台任务
- 多人游戏中用 [AI_ZONE]/[NO_AI] 地图标记约束 AI 建造区域

## 场景标签

 · 领域:游戏/AI 自动化

## 证据(README 行号)

> L3: **An AI engineer teammate for *Factorio 2.1* and *Space Age* that plans your factory and builds it by hand. Written 
> L56: - Plans ratios, power, belts, pipes, rails, and defenses, then walks an authorized engineer character over to build
> L120: `fai-mcp` exposes 15 tools split across reading base state and ratios, planning factories and space platforms, and

## 星数曲线

```mermaid
xychart-beta
    title "saudademjj/factorio-ai-commander-space-age 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4ef3043f3bcc` · [字段定义](../../DATASET.md)*
