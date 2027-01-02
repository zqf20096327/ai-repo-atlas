# Digital-Process-Tools/claude-remember

⭐ 233 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/Digital-Process-Tools/claude-remember) · 组织维护

**为编码 Agent 提供跨会话持久记忆的 Claude Code 插件**

通过挂钩编码 Agent 的生命周期实现会话连续性：会话自动保存后经 Haiku 压缩成分层摘要（单行→每日→每周），下次会话启动时由 SessionStart 钩子自动注入 identity/remember/today/recent/archive 等记忆文件，无需手动提示。支持 Claude Code、Codex、Antigravity 三个宿主，用已安装并认证的 CLI 做摘要（REMEMBER_SUMMARIZER 可选 claude/codex/auto）。依赖 Python 3.9+、Bash、jq，Windows 需 POSIX shell 且部分测试在 win32 上跳过；Antigravity 宿主缺少进程退出事件，无会话末尾冲刷。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分层压缩记忆：原始对话→单行摘要→每日段落，以最少 token 保留上下文
- SessionStart 钩子自动注入记忆文件，无需手动 prompt
- 支持 Claude Code / Codex / Antigravity 三个宿主及统一 marketplace 安装
- REMEMBER_SUMMARIZER 可选 claude/codex/auto 路由，并声明摘要调用的隔离与只读沙箱配置

## 适用场景

- 让编码 Agent 记住昨天的工作进展、踩过的坑和项目约定
- 跨会话交接：结束前 /remember 写交接笔记，下次自动加载
- 团队场景中保持 Agent 对项目规范和历史的连续认知

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L18: Claude Remember fixes that. It hooks into your coding agent's lifecycle — saving sessions automatically, compressin
> L64: /plugin marketplace add Digital-Process-Tools/claude-marketplace

## 星数曲线

```mermaid
xychart-beta
    title "Digital-Process-Tools/claude-remember 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 218 --> 234
    line [219, 220, 221, 222, 223, 224, 225, 226, 227, 228, 229, 230, 232, 233, 232, 232]
```

2026-12-04 219 → 2027-01-02 232（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `418b65147f11` · [字段定义](../../DATASET.md)*
