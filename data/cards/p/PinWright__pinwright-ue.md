# PinWright/pinwright-ue

⭐ 21 · C++ · MIT · 推送 2026-12-19 · [GitHub](https://github.com/PinWright/pinwright-ue) · [官网](https://pinwright.com) · 组织维护

**MCP 服务器让 AI 助手操作 Unreal Editor**

作为 Unreal Editor 插件运行本地 MCP 服务器的工具，把 Claude Code、Cursor、Gemini CLI 等既有 AI 编码助手接入编辑器。提供 68 个命名空间、约 1319 项编辑器操作，覆盖项目检查与导出、Blueprint/UMG 创作、关卡生成、材质与 Niagara 编辑、Play-In-Editor 会话录制与查询等。按 README 描述支持 Windows 与 Linux，需 C++ 编译器完成插件构建；MIT 许可，通过克隆 release 标签到项目 Plugins 目录安装。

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

- 以编辑器插件形式运行本地 MCP 服务器，接入既有 AI 编码助手
- 68 个命名空间、约 1319 项操作，含 6093 项自动化测试
- 支持关卡生成、网格/骨架/动画文本配方生成与 PIE 会话录制查询
- Setup 界面一键写入各助手的 MCP 配置

## 适用场景

- 用自然语言在 Unreal Editor 中生成关卡与 UMG 界面
- 让 agent 复现并修复编辑器内 bug
- 批量检查与导出项目资产供 agent 阅读

## 场景标签

 · 领域:游戏开发工具

## 证据(README 行号)

> L3: **Describe what you want in plain language and your AI coding assistant does it in the Unreal Editor:** builds Bluep

## 星数曲线

```mermaid
xychart-beta
    title "PinWright/pinwright-ue 星数(近 8 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-18", "2026-12-20"]
    y-axis "stars" 13 --> 22
    line [14, 15, 16, 17, 19, 20, 21, 21]
```

2026-11-21 14 → 2026-12-20 21（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d63bcb9fdade` · [字段定义](../../DATASET.md)*
