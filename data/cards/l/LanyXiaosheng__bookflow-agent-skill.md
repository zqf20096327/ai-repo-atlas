# LanyXiaosheng/bookflow-agent-skill

⭐ 14 · MIT · 推送 2026-09-17 · [GitHub](https://github.com/LanyXiaosheng/bookflow-agent-skill) · 个人维护 · 中文 README

**让 AI 代理按 HTTP/SSE 驱动 Bookflow 番茄短篇生产管线的技能文档**

以 SKILL.md 为入口的 Agent Skill 仓库，把调用 Bookflow（番茄短篇生产平台）API 的业务顺序、依赖链、易错点整理为代理可执行的指令：选题→立项→写章→QA→打包，正文走 SSE 流式接口。同一份文档声明兼容 Hermes、Grok Bot/Cursor、Claude Code、OpenAI Codex，差异仅在 skill 的发现与安装方式。人机边界明确：AI 出草稿，选题拍板与发布由人确认；仓库不含密钥，禁止自动发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一份 SKILL.md 跨 Hermes/Grok Bot/Cursor/Claude Code/OpenAI Codex 使用
- 完整短篇生产管线依赖链与防废稿纪律（409 依赖、idx 错位、QA 陷阱）
- HTTP+SSE 调用约定：event: done/error 处理、timeout ≥600s
- 安全边界：不存密钥、禁止自动发布、选题需用户拍板

## 适用场景

- 让 Claude Code/Cursor 里的代理端到端跑番茄短篇生产流程
- 在 Hermes 中按平台真实 API 执行选题、写章、QA 与打包
- 为代理整理 Bookflow API 调用顺序与运维踩坑参考

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: Agent skill for driving the **Bookflow / 番茄短篇** production platform end-to-end over HTTP/SSE. Same `SKILL.md` is mea
> L5: 这是一套 **Agent Skill**：让 AI 代理按真实 Bookflow 平台 API 跑完整短篇生产管线——选题 → 立项 → 写章 → 汇总升华 → 配套配图 → QA → 打包。AI 加速草稿；**选题拍板、敏感操作、
> L41: 同一份 `SKILL.md` 供下列代理使用：加载 skill 后，用 **HTTP + SSE** 调 Bookflow，方式相同。

## 星数曲线

```mermaid
xychart-beta
    title "LanyXiaosheng/bookflow-agent-skill 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-28 14 → 2026-12-29 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8280a64d3407` · [字段定义](../../DATASET.md)*
