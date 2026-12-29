# duncankmckinnon/thirdeye

⭐ 15 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/duncankmckinnon/thirdeye) · [官网](https://third3y3.com/) · 个人维护

**本地记录并导出各类 coding agent 会话轨迹的飞行记录仪**

面向本地与云端运行的 AI 编码 agent 的轨迹采集工具：通过被动 hooks、插件和会话文件读取，把提示、响应、工具调用、子代理、token 用量与成本写入本机 append-only 存储（~/.thirdeye），提供 CLI 检索（list/tail/search）、Web UI 查看、thirdeye eval 评估，并可选导出为 OpenTelemetry GenAI traces 至 Pydantic Logfire 或任意 OTLP 端点。安装走 Homebrew 或 uv/pipx/pip，交互式 thirdeye setup 完成接线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对 8 种编码 harness 提供 thirdeye add --<platform> 专用接入
- 本地 append-only 存储，离线可查询
- 可选导出 OTLP 至 Logfire 或任意 OpenTelemetry 后端，含 token/成本归一化统计
- 捆绑 6 个 agent skills，支持代理自查与 rubric 评估

## 适用场景

- 统一检索散落在各工具日志中的 agent 会话记录
- 将本地与云端 Cloud Agent 运行放到同一时间线查看
- 把 agent 会话以 GenAI trace 形式送入自有可观测性后端
- 让 agent 通过 skills 自查会话与用量

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L7: One durable, local-first flight recorder for every AI coding agent on your machine and in the cloud — searchable fro
> L25: - **Built for humans _and_ agents:** Inspect sessions in the Web UI or Pydantic Logfire, debug regressions from the
> L31: |**Claude Code**|CLI · IDE · App|`thirdeye add --claude`|Hooks + transcripts|

## 星数曲线

```mermaid
xychart-beta
    title "duncankmckinnon/thirdeye 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-18", "2026-12-22", "2026-12-29"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-11-30 13 → 2026-12-29 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `06e1a1e56a0d` · [字段定义](../../DATASET.md)*
