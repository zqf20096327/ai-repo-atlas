# leonardocardoso/poirot

⭐ 217 · Swift · MIT · 推送 2026-12-21 · [GitHub](https://github.com/leonardocardoso/poirot) · [官网](https://poirot.fyi) · 个人维护

**Claude Code 的原生 macOS 伴侣应用：浏览会话、查看 diff、重跑命令**

用 Swift 6 / SwiftUI 编写的原生 macOS 应用，读取 Claude Code 本地存储（~/.claude/ 下的 JSONL 转录、调试日志、历史、计划、内存文件）进行结构化解析与可视化。提供会话分析仪表盘（token 消耗、费用、模型分布）、订阅速率限额仪表、会话历史浏览、对话时间线渲染、⌘K 全局模糊搜索，以及 slash 命令、Skills、MCP 服务器、子代理、插件、Hooks 等配置项的浏览与管理，支持子代理的创建/编辑/导入导出。通过 Homebrew cask 分发，体积小于 6 MB，离线工作，无登录与追踪。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 ~/.claude/projects/ JSONL 转录并解析为结构化模型，实时文件监听自动更新
- 会话分析仪表盘：token 消耗、费用分解、模型分布与趋势
- 无登录读取 Claude Code 已存 OAuth token，显示 5 小时/7 天速率限额仪表
- 子代理管理：创建、编辑、复制、JSON 导入导出，含工具类别与持久记忆配置

## 适用场景

- 按项目浏览和检索 Claude Code 的历史会话与对话内容
- 查看各会话的 token 消耗、费用与订阅限额使用情况
- 可视化管理和编辑子代理、命令、Skills、MCP 服务器等配置
- 查看调试日志并将 Bash 命令一键在终端重跑

## 场景标签

 · 领域:开发工具/AI 编码辅助

## 证据(README 行号)

> L4:  A native macOS companion that lets you browse sessions, explore diffs, and re-run commands — all from a polished Sw
> L70: |**Sessions**|JSONL Transcript Parser|Parses `~/.claude/projects/` transcripts into structured models|
> L130: ||Provider System|Extensible `ProviderDescribing` protocol for multi-LLM support|

## 星数曲线

```mermaid
xychart-beta
    title "leonardocardoso/poirot 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-25"]
    y-axis "stars" 216 --> 219
    line [218, 217, 217]
```

2026-12-21 218 → 2026-12-25 217（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `14f4298dd1e8` · [字段定义](../../DATASET.md)*
