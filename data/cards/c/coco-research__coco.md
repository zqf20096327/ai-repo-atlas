# coco-research/coco

⭐ 324 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/coco-research/coco) · [官网](https://cocoresearch.org/coco/) · 组织维护

**为 Claude Code 等 AI 编码工具安装 239 技能与专家决策面板**

Coco 向用户已有的 AI 编码代理（Claude Code、Cursor、Codex、VS Code 等）安装一套技能、斜杠命令与子代理，核心是 /SI-Decide 决策流程：编排器按领域契合度、单元覆盖与观点冲突从 519 个专家人格中选 16-32 人组队，经可选 --debate 轮次后给出单一结论并列名 dissent，每条立场带公开来源引用；阶段状态写入磁盘，/clear 后可继续。安装走 npx 克隆固定 release 标签后运行 install.sh，文件留在本地、无遥测。核心 Apache-2.0，Super Intelligence 部分为专有。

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

- 519 个专家人格、13 个部门、239 个技能、389 个命令的目录
- 两阶段路由（嵌入或关键词回退）选 16-32 人组队并输出具名异议
- 阶段状态持久化到磁盘，聊天清空后决策可延续
- 通过 MCP server（coco mcp）以 stdio 接入任意 MCP 客户端

## 适用场景

- 在编码会话中就架构/迁移类决策获取多视角委员会裁决
- 决策后继续用配套技能做规划、评审、验证与 PRD
- 为团队生成跨部门专家评审命令（如 GRC、法务、金融）

## 场景标签

`提示工程` `编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Agent skills, slash commands and subagents for Claude Code, Cursor, Codex and other AI coding agents. One command in
> L72: - Install into Claude Code, Cursor, Codex, VS Code, or another adapter. Your model and your keys stay yours.

## 星数曲线

```mermaid
xychart-beta
    title "coco-research/coco 星数(近 17 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05"]
    y-axis "stars" 276 --> 844
    line [797, 783, 629, 630, 631, 632, 631, 354, 327, 328, 327, 326, 325, 324, 323, 324, 324]
```

2026-11-02 797 → 2026-12-05 324（-473）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `670e0e527b65` · [字段定义](../../DATASET.md)*
