# EVEDensity/Wheel-Mcp

⭐ 11 · TypeScript · MIT · 推送 2026-11-10 · [GitHub](https://github.com/EVEDensity/Wheel-Mcp) · [官网](https://evedensity.github.io/Wheel-Mcp) · 个人维护 · 中文 README

**连接 AI 助手与 Godot 项目的 MCP 服务器，用于运行游戏与验证修改**

Wheel-mcp 是一个 Godot MCP 服务器，将 Codex、Cursor 等 MCP 客户端接入真实的 Godot 项目与游戏运行时：发现场景/脚本/资源，以持久会话检查运行时属性，发送输入并等待物理帧，读取引擎诊断与运行时日志，用断言、日志与截图产出验证证据。提供 dev_loop 组合调用与 responseMode compact 以减少 token 与请求次数。稳定版面向 Windows、Godot 4.7.2、本地受信项目与 stdio；未发布到 npm，长会话/高负载、公开 HTTP 等不在稳定范围内，生产资格声明为 NOT_QUALIFIED。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 持久运行时会话：属性检查、输入发送、物理帧等待与显式断言
- dev_loop 将动作、断言与截图合并为单次验证调用
- headless 后台运行，截图通过离屏渲染窗口实现
- 发布包含运行时包、SBOM、校验和与验收回执

## 适用场景

- 让 AI 助手在 Godot 项目中运行测试场景并收集失败断言证据
- 调试 GDScript 时读取运行时状态与引擎诊断
- 应用补丁后重跑同一组检查并对比结果
- 在无窗口环境下后台验证游戏逻辑与物理行为

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: Wheel-mcp connects **Codex, Cursor and other Model Context Protocol (MCP) clients**
> L14: Your assistant writes the code. Wheel-mcp runs the checks and returns evidence.
> L48: **The client plans and writes code; Wheel-mcp executes bounded Godot operations and reports evidence.** This projec

## 星数曲线

```mermaid
xychart-beta
    title "EVEDensity/Wheel-Mcp 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-23", "2026-12-24"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-02 10 → 2026-12-24 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `bb2e40be64a2` · [字段定义](../../DATASET.md)*
