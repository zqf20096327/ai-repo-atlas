# huang-sh/PiX

⭐ 240 · TypeScript · MPL-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/huang-sh/PiX) · 个人维护 · 中文 README

**给 agent 用户的非线性会话工作台：会话为图，随时分支**

PiX 是一个把 AI agent 会话组织为图形结构的工作台：每轮对话是节点，可从任意消息分叉新分支、克隆当前分支做存点、双击节点在最多三个并排聊天列中对比分支，上下文随分支切换。内嵌 Pi 1.10.0 运行时及 MCP、Codemode、工具搜索扩展，桌面版捆绑 Cua Driver 提供桌面控制，内置模糊文件搜索、网页访问等扩展，CLI 与 GUI 共享会话树和后台主机。提供 Windows/macOS/Linux 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话组织为图结构：任意节点可分叉、继续或克隆分支，上下文随分支保留
- 最多三个并排聊天列，可对不同分支独立滚动与回复
- 内嵌 Pi 1.10.0，含 MCP、Codemode 与 tool-search 扩展，兼容 Pi v3 JSONL 会话
- 桌面版捆绑 Cua Driver，可在授予 OS 权限后检查窗口、点击与输入

## 适用场景

- 在同一会话图上并行尝试多种提示方案并对比结果
- 从失败的回答处分叉重试而不破坏原分支
- 通过 MCP 服务器扩展 agent 的工具能力
- 用 CLI 在多个终端并发运行同一会话树的不同分支

## 场景标签

`AI 助手` `Agent 框架` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A non-linear AI agent workbench — sessions are graphs: branch anytime, and context follows the branch
> L47: PiX embeds Pi 1.10.0, including its MCP, Codemode and tool-search extensions. Existing Pi v3 JSONL sessions keep wo
> L69: Desktop installers register the `pix` terminal command; macOS registers it on first launch after moving the app to 

## 星数曲线

```mermaid
xychart-beta
    title "huang-sh/PiX 星数(近 12 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 243 --> 251
    line [244, 245, 246, 247, 248, 247, 248, 249, 250, 246, 247, 247]
```

2026-11-20 244 → 2026-12-19 247（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `27b3294fb359` · [字段定义](../../DATASET.md)*
