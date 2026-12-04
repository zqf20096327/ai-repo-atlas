# sagarwaal/codeintel

⭐ 3 · Shell · MIT · 推送 2026-11-03 · [GitHub](https://github.com/sagarwaal/codeintel) · [官网](https://skills.sh/sagarwaal/codeintel/codeintel) · 个人维护

**给 AI 编码代理构建持久化代码库记忆的技能**

以 Agent Skills 形式提供的技能包：让编码代理分析仓库后把架构、组件依赖、工作流、测试缺口等发现连同证据写入本地 .codeintel/ 目录，后续会话直接复用而非重读仓库。支持 VERIFIED/INFERRED/SUSPECTED/STALE 置信标签、两阶段增量刷新（漂移检测后仅修补受影响文档）、六个可选只读子代理角色。本体是一组指令加小型 shell 脚本，不上传代码；安装方式覆盖多个代理的插件机制及手动复制。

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

- 证据背书的知识库：每条发现带置信标签与源码出处
- 两阶段增量刷新，按最后分析 commit 检测漂移并修补受影响文档
- 同一 skills/codeintel/ 文件夹可在 6+ 个代理间通用
- 可选六个只读子代理角色共享 evidence 模型，由单一 Knowledge Writer 汇总

## 适用场景

- 让新会话不用重新摸索就能理解大型代码库的架构
- 排查 bug 时追踪调用方与跨组件行为定位根因
- 规划功能时找出归属组件、参考实现与下游消费者
- 代码改动后刷新受影响的知识而保留用户笔记

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Persistent codebase memory for AI coding agents.**
> L14: Works with **Claude Code** · **OpenAI Codex** · **GitHub Copilot CLI** · **Cursor** · **Gemini CLI** · **Antigravit
> L208: No. CodeIntel is a set of instructions (a skill) plus small shell scripts. Your existing coding agent does the ana

## 星数曲线

```mermaid
xychart-beta
    title "sagarwaal/codeintel 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-04"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-04 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `88526fb345ba` · [字段定义](../../DATASET.md)*
