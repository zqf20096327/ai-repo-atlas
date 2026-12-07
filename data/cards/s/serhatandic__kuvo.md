# serhatandic/kuvo

⭐ 77 · Rust · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/serhatandic/kuvo) · [官网](https://kuvo.run/code) · 个人维护

**原生 macOS 编码 agent 桌面应用：给机器人命名分派任务，任意模型**

Kuvo Code 是基于 GPUI 的原生 macOS 桌面应用，为编码 agent 提供运行环境；引擎为未经修改的 opencode 官方二进制，应用校验其签名与 checksum 后在本地 box 中运行。界面按项目组织会话与 Git 变更审查，侧栏含文件、终端与 agent 可操作的浏览器。支持多机 SSH 接入、定时唤醒的 bots、群聊协作与端到端加密远程访问。需 Apple Silicon 与 macOS 26+，接受外部 issue 但不接受外部 PR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 引擎为官方签名的 opencode 二进制，下载时校验 checksum 与代码签名
- bots 具备记忆、定时唤醒与群聊，可部署到自有服务器持续运行
- 跨机 SSH 接入，会话与变更跟随对话所在计算机
- 侧栏浏览器中 agent 可读页、点击、输入并展示每步操作

## 适用场景

- 在 macOS 上用图形界面管理多项目的编码 agent 会话
- 给每个 bot 分派一个固定职责（如保持构建通过、发送晨会纪要）
- 在自有服务器上自托管持续运行的编码机器人
- 审查 agent 产生的 Git 变更并逐文件暂存或提交

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10: Kuvo Code is a native macOS harness for coding agents that works with any
> L73: - **The engine is opencode itself**: the official, signed `@opencode/cli`

## 星数曲线

```mermaid
xychart-beta
    title "serhatandic/kuvo 星数(近 5 点)"
    x-axis ["2026-11-14", "2026-11-18", "2026-11-20", "2026-11-28", "2026-12-07"]
    y-axis "stars" 73 --> 78
    line [74, 75, 76, 77, 77]
```

2026-11-14 74 → 2026-12-07 77（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `0660a0222c7f` · [字段定义](../../DATASET.md)*
