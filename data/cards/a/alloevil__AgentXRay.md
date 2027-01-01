# alloevil/AgentXRay

⭐ 16 · JavaScript · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/alloevil/AgentXRay) · [官网](https://alloevil.github.io/AgentXRay/) · 个人维护 · 中文 README

**本地查看 AI 编码 Agent 会话日志的 Web 面板，关联执行证据**

本地读取已有 AI 编码 Agent 会话日志的工具：Web 仪表盘支持 OpenClaw、Codex、Claude Code 等 7 个平台适配器，将工具调用、后台进程退出与编辑后的检查相互关联并链接到原始记录；另有离线 inspect CLI 输出结构化 JSON 报告，供 Agent、脚本或 CI 使用。不依赖埋点、模型调用或人工标注，核心浏览不发日志出本机。明确定位为证据查看器而非任务完成判定，排除根因推断与自动修复。以 npm 包分发，要求 Node.js ≥ 22.13。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取本地会话日志，无需埋点、模型调用或人工标注
- 关联编辑与前后检查记录、后台进程 launch→poll→exit 链
- 离线 inspect CLI 输出带哈希校验的结构化 JSON 报告
- 支持 7 个平台适配器（OpenClaw/Codex/Claude Code/Hermes/OMP/DeepSeek Harness/Gemini CLI）

## 适用场景

- 排查编码 Agent 会话中编辑后缺少后续检查的情况
- 在 CI 脚本中离线检查单个会话日志文件并获取 JSON 报告
- 浏览跨平台的工具调用、子 Agent、token 用量与成本记录

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: Read existing session logs locally. Connect tool calls, background exits and checks after edits to their original re
> L111: **Dashboard:** OpenClaw, Codex, Claude Code, Hermes, OMP, DeepSeek Harness and Gemini CLI. Hermes uses SQLite; the

## 星数曲线

```mermaid
xychart-beta
    title "alloevil/AgentXRay 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-02 16 → 2027-01-01 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `435a18c2c24e` · [字段定义](../../DATASET.md)*
