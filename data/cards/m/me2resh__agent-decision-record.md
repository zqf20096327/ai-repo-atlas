# me2resh/agent-decision-record

⭐ 56 · JavaScript · NOASSERTION · 推送 2026-11-23 · [GitHub](https://github.com/me2resh/agent-decision-record) · [官网](https://agdr.dev) · 个人维护

**记录 AI 编码代理技术决策的开放文档标准（AgDR）**

定义一种扩展自 ADR 的开放标准：AI 编码代理在做出技术选择时同步写入结构化 Markdown 决策记录（上下文、备选项、决定、权衡），含必需元数据（agent、model、trigger、timestamp）与 Y-statement 摘要，存于项目 docs/agdr/ 目录。提供 Markdown 与 JSON 两种序列化及 JSON Schema、校验脚本和 CI 工作流。以复制模板+校验器的零依赖方式接入任意 agent，也为 Claude Code、Codex、Cursor、Copilot、Windsurf 提供插件/规则/skill 形式的集成，另附 pre-commit hook。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AgDR 标准规范：模板、JSON Schema、SPEC.md 规范参考与示例
- 多 agent 集成：Claude Code 插件、Codex skill、Cursor/Copilot/Windsurf 规则文件、通用系统提示词
- CI 校验：schema 校验、链接检查、changelog 版本联动三个阻塞式工作流
- JSON 附加序列化（application/vnd.agdr+json）支持 API 与工具链

## 适用场景

- 让 AI 编码代理在选库/定架构时自动生成可审计的决策记录
- 团队回溯 AI 做过的技术决策并做 PR 审查
- 新人接手项目时重建 AI 决策的上下文

## 场景标签

 · 领域:软件工程/文档标准

## 证据(README 行号)

> L17: It's an open standard: a Markdown representation, a JSON serialisation, schemas for both, and validators that CI ru
> L43: ## Key Differences from ADR

## 星数曲线

```mermaid
xychart-beta
    title "me2resh/agent-decision-record 星数(近 7 点)"
    x-axis ["2026-10-30", "2026-11-06", "2026-11-08", "2026-11-21", "2026-11-28", "2026-11-30", "2026-12-02"]
    y-axis "stars" 51 --> 57
    line [53, 52, 53, 54, 55, 56, 56]
```

2026-10-30 53 → 2026-12-02 56（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `cede55728e9c` · [字段定义](../../DATASET.md)*
