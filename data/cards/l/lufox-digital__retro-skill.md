# lufox-digital/retro-skill

⭐ 37 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/lufox-digital/retro-skill) · [官网](https://github.com/netresearch/retro-skill) · 组织维护

**给 AI 编码 agent 做会话复盘并沉淀规则的 Claude Code 技能**

以 Claude Code 插件/技能形式分发的会话复盘工具：读取当前 agent 会话转录，先做确定性机械预扫描（22 种信号），再由 LLM 分类摩擦点、未达成目标与可复用经验，将每条发现路由到七个目的地（全局规则、项目 AGENTS.md、技能 PR、checkpoint、harness 工件等）。要求宿主为 Claude Code 或 Codex，依赖 uv、jq、git，可选 gh/glab 创建 PR。支持 Sweep/Spotlight/Outcome/Audit/Promote/Done 六种模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 机械预扫描 + LLM 分类的分层管线，先确定性切成本
- 七目的地权威优先路由，检查既有授权后执行或请求人工决策
- 六种模式覆盖单会话复盘、跨会话审计与记忆归位
- 通过 Claude Code 插件市场、skills 目录或 Composer 三种方式安装

## 适用场景

- agent 编码会话结束后复盘摩擦点并沉淀为持久规则
- 按月回顾历史会话的真实产出结果（revert/CI 失败）
- 整理堆积的本地记忆并归位到规范所有者文件
- 会话收尾时执行完成定义门禁检查

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **LLM-driven session retrospection for AI coding agents: runs in Claude Code and Codex, and reads opencode sessions 
> L19: In the terms used elsewhere: `/retro` is a blameless postmortem and lessons-learned loop for agentic coding session
> L43: |Claude Code|The host that runs the plugin and the `/retro` command|

## 星数曲线

```mermaid
xychart-beta
    title "lufox-digital/retro-skill 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-21", "2026-12-24"]
    y-axis "stars" 32 --> 38
    line [33, 34, 35, 36, 37, 37]
```

2026-12-05 33 → 2026-12-24 37（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 low · 依据 README sha `73cb58345ca0` · [字段定义](../../DATASET.md)*
