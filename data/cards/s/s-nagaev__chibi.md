# s-nagaev/chibi

⭐ 55 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/s-nagaev/chibi) · [官网](https://chibi.bot) · 个人维护

**自托管 Telegram 机器人：编排多家 AI 提供商完成任务**

Chibi 是自托管的异步 Telegram 机器人，将多个 AI 提供商、工具与子代理编排为单一对话接口，产出代码修改、研究综述、图像/视频/音乐生成与运维类任务结果。机制包括递归子代理派生、后台异步任务、文件系统与终端访问、持久化记忆、内置与自定义 skills、MCP 外部工具集成；支持线程中途切换提供商、按任务路由模型。运行需配置各提供商 API key，通过 pip 或 Docker 部署，另提供 stdio 协议供 TUI/VSCode/PyCharm/Neovim 前端接入。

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

- 多提供商编排：12 家一方提供商与 17 家聚合商，可在线程中途切换
- 递归子代理派生与后台异步长任务
- MCP 集成 GitHub、浏览器、数据库、Docker 等外部工具
- 图像/视频/音乐/语音多模态生成（Sun、ElevenLabs 等）

## 适用场景

- 在 Telegram 里让子代理并行跑测试、分析失败并给修复方案
- 委托后台任务收集资料并在指定时间交付综述
- 生成图像并配乐等多模态创作
- 团队通过 MCP 让机器人审查 PR 并更新文档

## 场景标签

`聊天机器人` `图像生成` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L27: **Chibi** is an asynchronous, self-hosted **Telegram-based digital companion** that orchestrates multiple AI provid
> L33: - **Autonomous execution.** Sub-agents work in parallel; long tasks run asynchronously.
> L39: Chibi supports multiple providers behind a single conversation. Add one key or many - Chibi can route per task.

## 星数曲线

```mermaid
xychart-beta
    title "s-nagaev/chibi 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 55 --> 57
    line [56, 56]
```

2026-12-04 56 → 2027-01-02 56（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `94497cf847c5` · [字段定义](../../DATASET.md)*
