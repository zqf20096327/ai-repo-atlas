# onebrain-ai/onebrain

⭐ 31 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/onebrain-ai/onebrain) · [官网](https://onebrain.run) · 组织维护

**为 AI 编码代理提供持久记忆与技能层的开源 AI OS**

OneBrain 是运行在本地的 AI OS 层，扩展 Claude Code、Gemini CLI、Codex、Qwen 等代理运行时：提供四层持久记忆（工作/情景/语义/知识，归档不删除）、31 个斜杠技能、OS 级定时任务（macOS/Windows/Linux 调度器）以及可携带的纯 Markdown vault 作为唯一事实源。由 Rust 编写的 onebrain-cli 提供索引、混合词法+向量搜索、任务查询等确定性操作；支持通过 Telegram 移动接收简报，内置 Web UI。同步功能仍为计划项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四层记忆体系：工作/情景/语义/知识，加休眠归档层，数据永不删除
- 31 个 vault 感知技能覆盖输入/处理/回忆/维护四个工作流阶段
- Rust 原生 CLI 提供混合词法+向量搜索，可经 MCP (stdio) 服务
- 多运行时共享同一 vault：Claude Code/Gemini CLI/Codex/Qwen/BYO LLM

## 适用场景

- 在不同 AI 编码代理之间切换时保留个人记忆与偏好
- 将日常想法自动分类归档为持久知识库
- 定时运行晨报/周报技能并推送到 Telegram

## 场景标签

`Agent 记忆` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L11:  OneBrain is a free, open-source AI OS layer: persistent memory, 31 skills, scheduled skills that report to your va
> L55: OneBrain doesn't compete with Claude Code, Gemini CLI, or any other AI harness — **it extends them**. Whichever har
> L62: |02|**Harness**|Agentic runtime|Bring your own — Claude Code · Gemini CLI · Codex · Qwen · ...|

## 星数曲线

```mermaid
xychart-beta
    title "onebrain-ai/onebrain 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 30 --> 32
    line [31, 31]
```

2026-11-26 31 → 2026-12-25 31（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `44bd3d9c63be` · [字段定义](../../DATASET.md)*
