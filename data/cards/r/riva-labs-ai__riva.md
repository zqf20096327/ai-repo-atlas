# riva-labs-ai/riva

⭐ 10 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/riva-labs-ai/riva) · [官网](https://www.rivalabs.ai/) · 组织维护

**AI agent 的本地可观测与控制中心：看清本机 agent 行为**

Riva 是一个本地优先的 AI agent 可观测性与控制平面，通过进程检测、hook 事件、JSONL 会话文件尾随和 OTLP 接收三条路径采集本机 agent 的运行数据，提供生命周期可见性、CPU/内存/令牌用量统计、工具调用事件流、会话取证分析、安全审计与 HMAC 链合规日志。自身不执行 agent 动作、不做决策，面向在本机运行多个 agent 框架并需要监控其行为的开发者。以 Python CLI/TUI 形式分发，含 Web 仪表盘与 macOS 菜单栏托盘（可选，需 Xcode CLT）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检测本机运行的 agent，覆盖 15+ 框架（Claude Code、Cursor、Cline、Windsurf、Codex CLI、Gemini CLI 等）
- 三条事件采集路径：Claude Code hooks、JSONL 会话尾随、OTLP HTTP 接收器
- riva forensic 会话取证：时间线、模式、决策与效率指标
- 安全审计与防篡改 HMAC 链合规日志，支持 CEF 导出至 SIEM

## 适用场景

- 监控本机多个 agent 的启动、崩溃、挂起与资源占用
- 追踪 agent 的令牌消耗、模型使用与工具调用频率
- 对 agent 会话记录做事后取证与交接简报
- 扫描环境变量中的泄漏 API 密钥与配置权限问题

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L21: Riva is a **local-first observability and control plane for AI agents**.
> L86: It **observes agent behavior** but does not execute agent actions.
> L138: - An AI agent

## 星数曲线

```mermaid
xychart-beta
    title "riva-labs-ai/riva 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-08"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-03 10 → 2026-12-08 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `a95a219c342e` · [字段定义](../../DATASET.md)*
