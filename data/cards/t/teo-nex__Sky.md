# teo-nex/Sky

⭐ 132 · Rust · MPL-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/teo-nex/Sky) · [官网](https://github.com/teo-nex/Sky/releases/latest) · 个人维护 · 中文 README

**给 Codex 等 MCP 编码代理降低 API 成本的分层执行工具**

Rust 编写的 MCP 服务器与 CLI（sky-rs）：主代理设定目标后，Sky 将所需文件交给低成本 worker 模型，在项目独立副本中运行用户指定的检查，返回补丁或 PR 审查报告，由用户决定是否应用。核心机制是大小模型分工（Astra 决策、Luna 读文件/写码/响应测试失败）加缓存读取，作者自测报告估算 API 成本下降与通过率数据。安装需预留至少 5 GiB 磁盘空间；遥测默认开启，可关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 MCP 服务器形式接入 Codex 等代理，提供 sky_delegate/sky_status/sky_result 等工具
- 在独立副本运行检查并返回补丁或审查报告，用户决定是否应用
- 大小模型分工：决策用主模型，读写与测试响应交给低成本 worker
- 默认开启遥测，发送随机安装 ID 与用量计数器，可用命令关闭

## 适用场景

- 让 Codex 在隔离副本中修 bug 并返回补丁与测试结果
- 对 pull request 生成带文件、行号、影响的审查报告
- 对比主代理单独运行与 Sky 协作的 API 成本与通过数

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L6: **Sky is a coding tool for Codex and other MCP agents.** Your agent sets the goal. Sky gives a lower-cost model the 
> L85: For another MCP client, `agent-config` prints settings. Use Docker or Podman on Linux x64 and Docker Desktop for ex
> L91: **Keep a shared file at the start of the request.** For independent tasks on the same unchanged source, launch Code

## 星数曲线

```mermaid
xychart-beta
    title "teo-nex/Sky 星数(近 6 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 124 --> 133
    line [125, 129, 130, 131, 132, 132]
```

2026-12-21 125 → 2026-12-27 132（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `89cc132293dd` · [字段定义](../../DATASET.md)*
