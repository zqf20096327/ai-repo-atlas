# backant-io/jevelry

⭐ 13 · TypeScript · MIT · 推送 2026-11-30 · [GitHub](https://github.com/backant-io/jevelry) · 组织维护

**让代码与编码 Agent 以结构化决策调用 Jev 决策模型并追踪对错的 CLI/库**

jevelry 提供 CLI、TypeScript 库与 TUI，把「工单分诊、bug 是否重复、测试失败归因」等小决策写成 jevel 文件，向 TypeSafe 托管的 Jev 或本地 Jev 兼容模型提问，返回带置信度的 act/mark/fall_back 三档类型化决策，并将每次提问写入本地日志供复核与阈值调优。内置 18 个现成 jevel，附带 agent skill 一次安装到多个编码 Agent。决策服务不可用时返回 fall_back 保持原路径。处于早期开发，格式与命令可能在 1.0 前变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- jevel 文件定义问题，返回 act/mark/fall_back 三档类型化决策与置信度
- 本地 Jev 兼容模型运行：按机器内存列出可选模型并经 llama-server 启动
- 决策持久日志、仪表盘与 Review 复核，可按真实结果调阈值
- 一次安装即成 Claude Code、Codex、Cursor、opencode、pi 的 agent skill

## 适用场景

- 让支持工单按团队与紧急度自动分诊，不确定时标记人工
- 在 CI 里判断测试失败是代码问题还是环境问题
- 编码 Agent 在流程中调用结构化决策并保留审计记录

## 场景标签

 · 领域:开发工具/决策自动化

## 证据(README 行号)

> L25: jevelry lets your code and your coding agent ask Jev, the decision model from TypeSafe, a small typed question and 
> L117:  "team": { "choice": "billing", "confidence": 1.0, "decision": "act" }
> L43: - **Typed decisions in code**: Load a jevel once and get a typed decision wherever your code asks

## 星数曲线

```mermaid
xychart-beta
    title "backant-io/jevelry 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-11-30 13 → 2026-12-29 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7efa140e3383` · [字段定义](../../DATASET.md)*
