# Violet-Evergarden-14/holo-theme-claude-ui

⭐ 3 · JavaScript · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/Violet-Evergarden-14/holo-theme-claude-ui) · [官网](https://github.com/Violet-Evergarden-14/holo-theme-claude-ui) · 个人维护 · 中文 README

**赫萝主题的 Claude Code Windows 桌面客户端外壳**

面向 Windows 用户的 Claude Code 桌面界面壳：不实现自有 agent，而是通过 @anthropic-ai/claude-agent-sdk 调用官方 claude 引擎，保留其工具链、skills、hooks 与配置。壳层提供模型优先选择（多 Base URL/API Key 来源管理、连通性检测）、TodoWrite 计划驱动的可折叠工作流面板、对话流程轨道、文件树/编辑器/PowerShell 终端/内置浏览器工作区。默认不含任何 API Key，Token 经 DPAPI 加密存储；仅构建 Windows x64 包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过官方 Claude Agent SDK 接入原生 claude 引擎，不改引擎
- 多来源模型接入：多个 Base URL/API Key、连通性检测、按来源切换会话
- TodoWrite 计划为顶层的工作流面板与对话流程轨道
- 文件树、Office/PDF 预览编辑、多个 PowerShell 终端、内置浏览器

## 适用场景

- 在 Windows 桌面上以图形界面运行 Claude Code agent
- 管理多个自定义 API 来源并按模型切换会话
- 可视化查看 agent 的计划步骤、命令输出与文件修改 diff

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: > 这不是另一个 agent。模型、工具、skills、hooks、子 agent、权限、上下文压缩全部来自
> L40: **Holo Claude** 是一个 Windows 桌面客户端。它不实现自己的 agent，而是通过
> L41: `@anthropic-ai/claude-agent-sdk`

## 星数曲线

```mermaid
xychart-beta
    title "Violet-Evergarden-14/holo-theme-claude-ui 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `53ce3d08dcd9` · [字段定义](../../DATASET.md)*
