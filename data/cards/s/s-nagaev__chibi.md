# s-nagaev/chibi

⭐ 56 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/s-nagaev/chibi) · [官网](https://chibi.bot) · 个人维护

**自托管 Telegram AI 伴侣机器人：编排多家模型执行任务**

Chibi 是一个自托管的异步 Telegram 机器人，将多个 AI 提供商、工具与子代理编排为一个对话界面，产出代码修改、研究综述、图像/视频/音乐生成与运维任务结果。核心机制包括：按任务路由不同模型、可递归派生的并行子代理、后台异步长任务、文件系统与终端工具（带审核）、持久记忆与上下文自动摘要、MCP 扩展（GitHub/浏览器/数据库等）。需为每个提供商配置 API key，支持用户白名单与访问控制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一对话内多提供商编排，可中途切换模型并按成本/能力/速度选择
- 递归子代理与后台异步任务执行
- MCP 集成（GitHub、浏览器、数据库、Docker、Blender/Figma）
- 图像/视频/音乐/语音多模态生成，支持自定义 skills 目录

## 适用场景

- 在 Telegram 中让子代理并行跑测试、分析失败并给出修复建议
- 派研究代理汇总资料并定时交付综述报告
- 生成配图与音乐等多模态内容
- 通过 MCP 让机器人审查 PR 并更新文档

## 场景标签

`聊天机器人` `图像生成` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L27: **Chibi** is an asynchronous, self-hosted **Telegram-based digital companion** that orchestrates multiple AI provid
> L39: Chibi supports multiple providers behind a single conversation. Add one key or many - Chibi can route per task.

## 星数曲线

```mermaid
xychart-beta
    title "s-nagaev/chibi 星数(近 6 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-13", "2026-11-20", "2026-12-02", "2026-12-04"]
    y-axis "stars" 53 --> 58
    line [55, 54, 56, 57, 56, 56]
```

2026-11-01 55 → 2026-12-04 56（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `edb58cae4f84` · [字段定义](../../DATASET.md)*
