# ur-sriram/boilerplate

⭐ 4 · JavaScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/ur-sriram/boilerplate) · [官网](https://ur-sriram.github.io/boilerplate/) · 个人维护

**为 AI 编码 agent 准备的现成工作区：377 技能+护栏+自检**

一个 GitHub 模板仓库，克隆后运行一条引导命令即可生成新项目：为 13 个 AI 编码 agent 预接 377 个技能（每个附使用规则）、7 个按需加载的规则文件、10 个斜杠命令（/plan、/tdd、/review 等）与 10 套仓库自检脚本。通过 hook 阻止项目目录外的文件写入，所有缓存与 MCP server 限定在项目内，跨会话记忆以本地方式存储、写入时清除密钥。安装后 agent 自动读取 AGENTS.md 获取规则与技能入口。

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

- 377 个技能统一索引于 skills-index.md，按需加载
- 同一套规则/技能/命令适配 13 个 agent，12 个由 verify-adapters.py 自动校验
- 项目级护栏：禁止目录外写入、缓存收敛到项目内、写入时清除密钥
- 10 套自检在 CI 与本地运行，检测脚本解析、链接、文件行数与技能接线漂移

## 适用场景

- 用模板新建项目并让多个 AI agent 共用同一套工作规范
- 以 /plan→/tdd→/verify 流程让 agent 先写规格再测试驱动实现
- 用 /remember 与 /recall 在会话间留存并检索项目决策

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A ready-made workspace for AI coding agents — 377 curated skills, project-local guardrails and a 10-suite self-che
> L26: |🧩|**Works with 13 AI agents**|Claude Code, Cursor, Codex, Copilot, OpenCode, Junie, Kimi, Goose, Qoder, Windsurf, 
> L91: Point your agent at the project folder. It reads `AGENTS.md` automatically, and

## 星数曲线

```mermaid
xychart-beta
    title "ur-sriram/boilerplate 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-19 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1b350ba8ae5b` · [字段定义](../../DATASET.md)*
