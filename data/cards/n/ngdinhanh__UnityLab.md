# ngdinhanh/UnityLab

⭐ 5 · C# · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/ngdinhanh/UnityLab) · [官网](https://ngdinhanh.github.io/UnityLab/) · 个人维护

**给 Unity 开发者的 C# 热重载工具与 Unity MCP 服务器**

面向 Unity 开发者的两合一工具包：一是独立的约 0.15s C# 与资产热重载，可在 Play Mode 下编辑 C#、纹理、Shader、Spine、JSON/TextAssets 而不丢失游戏状态，附带 Compile Guard 与 Reload Profiler，无需任何 AI 配置即可使用；二是可选的 MCP 服务器，将 Claude Code、Codex、Gemini、Cursor 等 MCP 客户端接入 Unity 编辑器，提供 22 个默认工具（完整 39 个），支持自动编译、运行、UI 交互、状态断言与截图的一键自动测试。通过 .unitypackage、OpenUPM 或源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Play Mode 下热重载 C# 与纹理/Shader/Spine 等资产，保留游戏状态
- 内置 MCP 服务器，提供 compact 22 工具默认档与 39 工具完整档
- 单次调用完成编译、运行、UI 点击、帧步进、状态断言与截图的自动测试
- 本地 127.0.0.1 认证与 30s 多 Agent 轮次队列恢复

## 适用场景

- Unity 开发中跳过 Domain Reload，保存即热更新代码与资产
- 让 Claude Code/Cursor 等 AI 客户端直接操作 Unity 编辑器迭代游戏
- 对 Unity 项目做无人值守的自动化 Playtest 与 Console 错误读取

## 场景标签

 · 领域:游戏开发工具

## 证据(README 行号)

> L18: **UnityLab** gives Unity developers **two tools in one free Apache-2.0 package**:
> L21: 2. **Optional Built-in Unity MCP Server** — connect **Claude Code**, **Codex**, **Gemini**, **Cursor**, or any MCP 

## 星数曲线

```mermaid
xychart-beta
    title "ngdinhanh/UnityLab 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-29"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-26 3 → 2026-12-29 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `def30f77e3c8` · [字段定义](../../DATASET.md)*
