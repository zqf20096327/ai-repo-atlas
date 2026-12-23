# event4u-app/agent-config

⭐ 20 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/event4u-app/agent-config) · [官网](https://event4u.app) · 组织维护

**为 20 种 AI 编码工具安装技能/规则/命令，强制先验证再宣称完成**

以 npm 包形式安装到用户级 AI 工具配置的技能、规则、斜杠命令与子代理集合：编译进 20 种编码工具各自格式，要求代理在宣称完成前分析代码、写测试并实际执行验证；在 Claude Code 上可通过钩子阻止未验证的回合结束。含 /work、/review:changes 等 220 个命令、122 条规则，按角色 profile（developer/founder/content_creator 等）选择性安装。限制：Token 成本最高 7.8×；除 Claude Code 外规则仅为指令非强制；仅 macOS/Linux/WSL2，Node 22.6+。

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

- 编译进 20 种 AI 编码工具，SKILL.md 开放格式，仓库内仅留 agents/overrides/
- production-validator 只读检查器查找 mock/占位符并要求运行证明
- 每一处 README 数字带可复跑的证据标记，构建失败即拒绝
- code-graph map 离线绘制仓库调用/测试覆盖/影响面地图

## 适用场景

- 让编码代理改动代码后必须实际运行验证才能说完成
- 在 PR 前用多审查视角合并检查本地 diff
- 为非工程角色（创始人/内容创作/财务）配置领域技能集

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L166: Agent Config is a set of skills, agent rules, slash commands and guidelines that it writes into each AI tool's own
> L168: It is not an agent. Your AI agent still runs the loop, calls the LLM and uses its own tools; the package changes w
> L187: `init` detects 23 AI coding tools and works with 20 of them. What a tool gets depends on its tier:

## 星数曲线

```mermaid
xychart-beta
    title "event4u-app/agent-config 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-23"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-24 19 → 2026-12-23 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `335217c286b8` · [字段定义](../../DATASET.md)*
