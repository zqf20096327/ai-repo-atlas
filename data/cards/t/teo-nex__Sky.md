# teo-nex/Sky

⭐ 129 · Rust · MPL-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/teo-nex/Sky) · [官网](https://github.com/teo-nex/Sky/releases/latest) · 个人维护

**为 Codex 等 MCP agent 降低代码与 PR 审查成本的工具**

Sky 是面向 Codex 及其他 MCP agent 的编码工具：主 agent 设定目标后，Sky 将所需文件交给更低成本的 worker 模型，在独立副本中运行测试并返回补丁或审查报告，由用户决定是否应用；也可从终端直接调用 sky-rs。作者声称在其 5.0.8 RC4 测试中每接受一次运行的估计 API 成本从 3.82¢ 降至 0.98¢，48/48 通过。分发形式为预编译二进制压缩包，安装时默认开启遥测，可用 --no-telemetry 或命令关闭。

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

- 将编码任务委派给低成本 worker 模型，在独立副本运行检查并返回补丁
- PR 审查输出含文件、行号、影响与复现步骤的报告
- 提供 sky_delegate/sky_status/sky_result 等 MCP 工具与断线恢复
- 支持 macOS(Apple Silicon)/Windows x64/Linux x64 及 Docker/Podman 外部检查

## 适用场景

- 让 Codex 用低成本模型执行明确的修复或实现任务
- 对 pull request 做结构化审查并核验引用行
- 对比单独运行与 Sky 运行的 API 成本与通过率

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L6: **Sky is a coding tool for Codex and other MCP agents.** Your agent sets the goal. Sky gives a lower-cost model the 
> L18: ## Try it in Codex
> L85: For another MCP client, `agent-config` prints settings. Use Docker or Podman on Linux x64 and Docker Desktop for ex

## 星数曲线

```mermaid
xychart-beta
    title "teo-nex/Sky 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 124 --> 130
    line [125, 129]
```

2026-12-21 125 → 2026-12-22 129（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d251b4d753a4` · [字段定义](../../DATASET.md)*
