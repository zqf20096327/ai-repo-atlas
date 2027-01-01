# zxpmail/ReqForge

⭐ 19 · JavaScript · MIT · 推送 2026-11-18 · [GitHub](https://github.com/zxpmail/ReqForge) · [官网](https://github.com/zxpmail/ReqForge#readme) · 个人维护 · 中文 README

**给创始人/PM/独立开发者的 Claude Code 等 AI 客户端 Agent 框架**

面向 Claude Code、Cursor、OpenCode、Gemini CLI 的开源 Agent Harness：通过 skills、hooks、memory 与演进机制约束模型，使开发过程可验证而非仅对话。工作流覆盖 Spec → Plan → Build → Review → Release，存量项目走 /change-manager。核心机制包括 SoT 注册表门控、acceptance-readonly 门控、forge-verify 九项检查与 forge-loop 循环。使用时无需 npm 安装，将 adapter 文件复制进项目即可；仅仓库贡献需 Node.js + pnpm。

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

- Spec→Plan→Build→Review→Release 全流程工作流，含存量项目 /change-manager
- SoT Gate 与 Acceptance-Readonly Gate 等人工拥有的防篡改层
- forge-verify 提供 9 项检查与 failure_class 失败分类
- LLM 协议自适应层：按 ANTHROPIC_BASE_URL 在 Anthropic Messages 与 OpenAI Chat Completions 间路由

## 适用场景

- 把需求从规格一路推进到可发布的产品
- 在 Claude Code / Cursor 等 AI 客户端中获得可验证的编码纪律
- 在已有代码库上做受约束的增量变更
- 对 AI 产出建立证据链与验收门控

## 场景标签

`Agent 框架` `编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Open-source Agent Harness** for Claude Code, Cursor, OpenCode, and Gemini CLI — skills, hooks, memory, and evoluti
> L9: **Harness in one line:** the model is the CPU; the harness is the OS — orchestration, memory, guardrails, and valida
> L13: **No npm install required to use the framework** — copy adapter files into your project and open your AI client. No

## 星数曲线

```mermaid
xychart-beta
    title "zxpmail/ReqForge 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-01"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-12-03 18 → 2027-01-01 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `e9ca8d8bfce0` · [字段定义](../../DATASET.md)*
