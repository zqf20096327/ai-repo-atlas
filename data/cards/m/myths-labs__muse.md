# myths-labs/muse

⭐ 39 · Python · MIT · 推送 2026-11-06 · [GitHub](https://github.com/myths-labs/muse) · [官网](https://github.com/myths-labs/muse) · 组织维护 · 中文 README

**面向 AI 结对编程的 Markdown 治理系统：跨会话记忆与角色管理**

基于纯 Markdown 的 AI 结对编程治理系统，附带 Python 连续性运行时。通过 /resume、/save、/bye 等命令组装与保存上下文，提供双层持久记忆（memory/ 短期 + MEMORIES.md 长期）、角色隔离、68 个内置技能、TF-IDF 记忆搜索、每 10 轮自动防御性保存与上下文健康检查。通过安装脚本适配 Claude Code、Cursor、Windsurf、Gemini CLI 等支持系统提示词的客户端，支持 git clone 加 setup.sh 或多工具安装脚本部署。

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

- 双层持久记忆：memory/ 日志快照 + /distill 蒸馏至 MEMORIES.md
- 角色隔离与跨角色指令队列（build / QA / growth 各自独立上下文）
- 每 10 轮静默自动保存与 /resume crash 崩溃恢复三级防御
- 提供适配多种 AI 客户端的 install.sh 安装脚本

## 适用场景

- 长对话中被压缩丢失关键决策时自动保存并恢复
- 跨会话继续之前未完成的开发工作
- 在多角色工作流中隔离构建与 QA 的上下文

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L35: MUSE is a Markdown-based governance system for AI pair programming, with a Python runtime for guarded continuity. I
> L82: **Works with**: Claude Code · OpenClaw · OpenCode · Cursor · Windsurf · Gemini CLI · Codex CLI · Copilot · Aider · 
> L84: |Tool|Install Command|Format|

## 星数曲线

```mermaid
xychart-beta
    title "myths-labs/muse 星数(近 6 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-25", "2026-12-06"]
    y-axis "stars" 35 --> 41
    line [36, 38, 39, 40, 39, 39]
```

2026-11-06 36 → 2026-12-06 39（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `7f79db8f7732` · [字段定义](../../DATASET.md)*
