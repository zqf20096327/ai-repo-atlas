# ViviQuan/agnescode

⭐ 10 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/ViviQuan/agnescode) · [官网](https://github.com/ViviQuan/agnescode) · 个人维护 · 中文 README

**内置免费 Agnes AI 的终端 AI 编程 Agent**

基于 OpenCode 的 fork，作为终端原生 AI 编程 Agent 运行，内置 Agnes AI 提供商（免费多模态 API，支持文本与图像输入）。支持接入任何 OpenAI 兼容提供商，通过 /connect 命令添加。功能包含 build/plan 双 Agent 模式（Tab 切换）、完整 TUI（侧边栏、Diff 查看器、34 个主题）、MCP 服务器连接、LSP 代码智能与插件系统，通过 JSON 文件配置提供商、权限、MCP 与主题。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Agnes AI 提供商，4 个模型含 512K/1M 上下文，图像输入、流式与工具调用
- 支持任何 OpenAI 兼容提供商，/connect 添加多个提供商
- build（全工具权限）/plan（只读分析）双 Agent 模式
- 完整 TUI：侧边栏、Diff 查看器、MCP、LSP、插件系统

## 适用场景

- 在终端里用免费 API 让 AI 读取和修改代码
- 只读模式下让 AI 分析代码库并设计方案
- 接入自己的 OpenAI 兼容提供商作为编程 Agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: AgnesCode is a terminal-native AI coding agent that comes with the **Agnes AI** provider built-in — free multimodal
> L95: AgnesCode is built as a fork of OpenCode. It inherits OpenCode's core architecture (TUI, multi-provider, LSP, MCP, 

## 星数曲线

```mermaid
xychart-beta
    title "ViviQuan/agnescode 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-18", "2026-12-19"]
    y-axis "stars" 9 --> 12
    line [10, 11, 10, 10]
```

2026-12-04 10 → 2026-12-19 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `252c8784eba5` · [字段定义](../../DATASET.md)*
