# me2resh/agent-decision-record

⭐ 55 · JavaScript · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/me2resh/agent-decision-record) · [官网](https://agdr.dev) · 个人维护

**让 AI 编码代理实时记录技术决策的开放文档标准（AgDR）**

一项开放标准：规定 AI 编码代理在做出技术决策（选库、选模式、架构取舍）时，以结构化 Markdown 文件写入 docs/agdr/ 目录并随代码提交，记录上下文、备选项、决策与接受的权衡，附带模型、触发方式、时间戳等审计元数据。提供 Markdown 与 JSON 两种序列化、对应 JSON Schema、校验脚本与 CI 工作流；通过 Claude Code 插件、Codex/Cursor/Copilot/Windsurf 规则文件、系统提示词或预提交钩子接入。采用方式为零依赖拷贝模板+Schema+校验器，按 tag 版本固定。许可证为 CC BY 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Markdown + JSON 双序列化，各自提供 JSON Schema 与校验器
- 提供 Claude Code 插件、Codex/Cursor/Copilot/Windsurf 规则与通用系统提示词接入方式
- 每条记录含必填元数据：agent、model、trigger、timestamp、status
- CI 校验、链接检查与 CHANGELOG 版本联动三项 GitHub Actions 工作流

## 适用场景

- 让团队里运行的 AI 编码代理自动留下可审计的技术决策记录
- 新成员追溯此前由 AI 做出的选库与架构决策理由
- 在 CI 中拒绝格式不合规的决策记录文件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L17: It's an open standard: a Markdown representation, a JSON serialisation, schemas for both, and validators that CI ru
> L56: AgDR is a plain standard, not a product — **you don't need ApexYard or any framework to use it.** The fastest on-ra
> L187: |Tool|Format|Location|

## 星数曲线

```mermaid
xychart-beta
    title "me2resh/agent-decision-record 星数(近 7 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-21", "2026-11-28", "2026-11-30", "2026-12-06", "2026-12-07"]
    y-axis "stars" 51 --> 57
    line [52, 53, 54, 55, 56, 55, 55]
```

2026-11-07 52 → 2026-12-07 55（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `6ef1f6884d25` · [字段定义](../../DATASET.md)*
