# sohaibt/product-mode

⭐ 164 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/sohaibt/product-mode) · [官网](https://sohaibthiab.me/product-mode/) · 个人维护

**为用编码 agent 的 PM 与工程团队提供产品判断准则的指令文件**

提供一份可放入项目的 CLAUDE.md / AGENTS.md 指令文件，内容为 7 条产品原则（问题框定、假设显性化、最小变更、取舍说明、以结果定义完成、上线前埋点、决策日志），外加 5 问 pre-flight 清单与豁免规则表，灵感来自 Karpathy 的观察。通过 curl 下载或手动合并使用，另有可选 Node CLI（npm 安装，需 Node 20.19+），提供 checklist、decision、trivial 等命令并向 agent 聊天安装 /preflight、/decision、/product-review 斜杠命令。文件不知道用户的具体业务，缺失证据需自行补充。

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

- 7 条产品原则 + pre-flight 清单 + 何时可跳过严谨流程的判定表
- 可选 CLI 生成并保存清单与决策记录到 .product-mode/ 目录
- 向 Claude Code/Codex/Cursor 安装 /preflight、/decision、/product-review 斜杠命令
- /product-review 按七原则检查计划、代码变更或仓库并只读输出缺口

## 适用场景

- 让 Claude Code/Cursor 在写代码前先做问题框定与范围收敛
- 团队用决策日志避免重复犯错
- 独立开发者给自己加防范围蔓延的护栏
- 检查开发计划是否符合最小变更与可衡量结果原则

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: Free, MIT-licensed instructions for framing the problem, cutting scope, naming tradeoffs, and defining success. A dr
> L103: The instruction files work on their own. The CLI provides interactive commands that save checklists and decision l

## 星数曲线

```mermaid
xychart-beta
    title "sohaibt/product-mode 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-12-02", "2026-12-06", "2026-12-18"]
    y-axis "stars" 161 --> 172
    line [171, 163, 162, 163, 164, 164]
```

2026-11-19 171 → 2026-12-18 164（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `98a5e40085a9` · [字段定义](../../DATASET.md)*
