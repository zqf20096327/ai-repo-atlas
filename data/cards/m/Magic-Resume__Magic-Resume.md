# Magic-Resume/Magic-Resume

⭐ 106 · TypeScript · MIT · 推送 2026-11-04 · [GitHub](https://github.com/Magic-Resume/Magic-Resume) · [官网](https://www.magic-resume.cn) · 组织维护 · 中文 README

**本地优先的简历编辑器，AI 以逐条 diff 提议修改**

Kenmet（原 Magic Resume）是一个开源求职工作台：浏览器端简历编辑器（20 套模板、实时打印级预览、导入 PDF/Word/图片/Markdown、导出 PDF/PNG/JSON），配合自托管的 Polaris AI 助手。AI 修改以逐条 diff 呈现，用户逐条接受或跳过；agent 基于 DeepAgents/LangGraph 构建，会话检查点存于 SQLite，可跨页面刷新恢复。简历存于浏览器 IndexedDB，模型密钥仅随请求携带。编辑器可脱离 agent 独立运行；面试与云同步属托管版功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 修改以逐条 diff 提议，未接受不保存
- 简历本地存于 IndexedDB，密钥加密存放且服务器不存
- agent 校验简历与源材料，标记无法在源材料中找到的经历条目
- MCP 服务器供 Claude Code/Codex/Cursor 读写简历

## 适用场景

- 针对职位描述优化并翻译简历
- 从零创建简历并按目标岗位打分
- 用 AI 编码工具通过 MCP 编辑托管账户中的简历

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L86: `pnpm dev` starts the editor on http://localhost:3000 and the agent on `http://127.0.0.1:4000`. Editing works witho
> L114: - **The agent** (`apps/agent`) is a DeepAgents harness on LangGraph with a Fastify HTTP layer. It mounts the skill

## 星数曲线

```mermaid
xychart-beta
    title "Magic-Resume/Magic-Resume 星数(近 6 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-26", "2026-12-05", "2026-12-07"]
    y-axis "stars" 101 --> 107
    line [102, 103, 104, 105, 106, 106]
```

2026-11-07 102 → 2026-12-07 106（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `88ce371d1a72` · [字段定义](../../DATASET.md)*
