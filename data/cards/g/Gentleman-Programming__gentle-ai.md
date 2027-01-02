# Gentleman-Programming/gentle-ai

⭐ 10,193 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Gentleman-Programming/gentle-ai) · [官网](https://gentlemanprogramming.com/gentle-ai/) · 组织维护

**为既有 AI 编码 agent 配置记忆、工作流与审查的工具**

以 MIT 许可发布的配置工具：为用户已在使用的 AI 编码 agent（宣称支持 17-18 种，含 Pi、OpenCode、Claude Code、Codex、Cursor 等）统一写入持久记忆（Engram）、ODD 工作流、技能库、MCP 服务器、人设与可选的有界审查（RDD）。核心机制是 gentle-ai 二进制从磁盘文件读取变更状态并返回四种公开状态之一，使下一步流转不由模型决定。macOS 用 Homebrew 安装，Windows 因签名问题暂时从源码用 Go 安装；Windows 官方二进制与 Scoop 暂不可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 为 17 种 AI 编码 agent 提供原生配置集成
- Engram 持久记忆层：跨会话保存并复用项目决策
- gentle-ai 二进制确定性返回下一步状态（Working/Checking/Ready/Needs your decision）
- RDD 审查默认开启可关闭（gentle-ai review mode disable），配置写入前自动快照备份

## 适用场景

- 给多个编码 agent 统一配置持久项目记忆与工作流
- 让 agent 的小改动保持轻量、大改动保留可恢复的特性文档
- 对高风险变更按风险分级执行只读审查

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  The deterministic engineering environment for the AI agent you already use.
> L171: Gentle-AI brings its shared workflow to Pi, OpenCode, Claude Code, Codex, and thirteen more agents. Each integrati

## 星数曲线

```mermaid
xychart-beta
    title "Gentleman-Programming/gentle-ai 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9701 --> 10225
    line [9744, 9763, 9782, 9791, 9846, 9908, 9926, 9947, 9966, 9975, 9991, 10005, 10028, 10042, 10052, 10061, 10074, 10082, 10098, 10107, 10112, 10115, 10119, 10149, 10166, 10182, 10182]
```

2026-12-04 9,744 → 2027-01-02 10,182（+438）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d93d833816a9` · [字段定义](../../DATASET.md)*
