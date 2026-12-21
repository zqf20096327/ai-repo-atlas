# Dannykkh/skill-olympus

⭐ 10 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Dannykkh/skill-olympus) · 个人维护 · 中文 README

**为编码 CLI 提供 98 技能+49 代理+跨会话记忆的工作流套件**

面向独立开发者的生产导向 harness，为 Claude Code、Codex CLI、Antigravity CLI、Grok Build、OpenCode 等编码 CLI 安装工作流技能、目录与 hooks，不替换各 CLI 的原生 worker。核心入口 /zeus 将一句话需求转为规划产物、实现、检查、可执行测试与证据报告；/chronos 运行 FIND→FIX→VERIFY 循环；/minos 执行 Playwright 浏览器测试；Mnemo 组件跨会话保存对话与记忆。安装会修改全局 CLI 配置并写入受管规则块，安装前自动备份，可恢复；需要 Git 与 Node.js LTS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /zeus 一条命令驱动设计→构建→检查→测试→交付全流程
- Mnemo 跨 CLI 持久记忆：对话保存、MEMORY.md 回忆与可续接交接
- 安装前自动备份受管文件并输出 verification.json 校验结果
- 支持 4 个集成 CLI + Devin 兼容 + 2 个 skills-only 宿主

## 适用场景

- 用一个命令从需求句子跑通 SaaS 全流程交付
- 跨会话续接编码任务并检索历史对话与决策
- 为多个编码 CLI 统一安装技能与 hooks

## 场景标签

`编码 Agent` `浏览器自动化` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L24: Skill Olympus is a production-oriented harness for solo builders using **Claude Code**, **Codex CLI**,
> L49: |**Memory across sessions**|`mnemo` recalls conversational context from tags and evidence, keeps existing memories 
> L122: Requires Git and Node.js LTS. The target AI CLI can be installed before or after Olympus; rerun the

## 星数曲线

```mermaid
xychart-beta
    title "Dannykkh/skill-olympus 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-21"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-17 10 → 2026-12-21 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `f5273276a816` · [字段定义](../../DATASET.md)*
