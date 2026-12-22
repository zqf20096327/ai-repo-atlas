# huang-sh/PiX

⭐ 240 · TypeScript · MPL-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/huang-sh/PiX) · 个人维护

**面向 AI agent 用户的非线性会话工作台：分支即上下文**

PiX 是桌面端 AI agent 工作台，把会话组织为向右生长的图：每轮对话是一个节点，任意节点可分叉出新分支，上下文随分支切换而切换。支持从任意消息分叉、克隆分支作存档点、最多三列并排比较分支；会话沿用 Pi 原生格式，兼容已有 JSONL 会话。内嵌 Pi 1.10.0 及其 MCP、Codemode 扩展，捆绑文件搜索扩展与桌面控制驱动；桌面安装包自带运行时，无需单独安装 Node.js，并注册 pix 命令行工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 会话即图结构：任意节点可分叉，死路保留在图上可随时回溯
- 上下文跟随分支，支持最多 3 列并排聊天比较不同分支
- 内嵌 Pi 1.10.0 运行时，含 MCP、Codemode、tool-search 扩展
- 桌面安装包注册 pix CLI，任务可在 CLI 退出后后台继续

## 适用场景

- 同一问题尝试多种提示词或方案并排比较效果
- 编码任务失败后从某轮分叉换思路重试，不污染原分支
- 通过 Pixie 委派 agent 跑测试、修复并交叉验证
- 在图上回看并整理项目历史决策记忆

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A non-linear AI agent workbench — sessions are graphs: branch anytime, and context follows the branch
> L11: A PiX session is not a line — it is a graph that keeps growing: every conversation turn is a node, and any node can
> L49: 1. Open a project and configure a chat model in **Settings → Model**.

## 星数曲线

```mermaid
xychart-beta
    title "huang-sh/PiX 星数(近 11 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22"]
    y-axis "stars" 239 --> 251
    line [246, 247, 248, 247, 248, 249, 250, 246, 247, 240, 240]
```

2026-11-23 246 → 2026-12-22 240（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `7aae4f2455bf` · [字段定义](../../DATASET.md)*
