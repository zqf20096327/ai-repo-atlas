# SourceShift/mini-ork

⭐ 35 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/SourceShift/mini-ork) · [官网](https://miniork.dev) · 组织维护 · 中文 README

**让 AI agent 用证据证明修复有效的任务编排运行时**

mini-ork 将一个目标转化为跨多模型的计划化、执行并验证的运行流程：classify → plan → execute → verify → reflect。主打 code-fix 配方：通过静态检查、用户指定的验证命令以及对旧代码重放测试来判定结果，无测试命令则运行不出结论、不发布；独立 reviewer 模型可否决但不能制造通过。certify 命令复现 bug、用生成的不变量在 Docker 沙箱攻击补丁，返回 PROVEN/REFUTED/UNVERIFIED 及 JSON 证书，可在 CI 中门控。附 ContextNest 本地记忆服务、Zed/Claude Code/Codex/Gemini CLI 插件集成与 Python wheel 嵌入接口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- certify 命令返回 PROVEN/REFUTED/UNVERIFIED 结论与证据，可被 CI 门控
- code-fix 流程以验证命令重放为判据，reviewer 模型只能否决不能制造通过
- 可选集成 ContextNest 本地记忆服务与 Zed、Claude Code、Codex、Gemini CLI 插件
- 提供 Python wheel 供嵌入式使用（Crucible、dispatch_model 等原语）

## 适用场景

- 让 AI 写的 bug 修复必须通过旧代码失败、新代码通过的测试重放才算完成
- 在 CI 中自动拒绝只特判报告用例、无法泛化的补丁
- 在 Claude Code/Codex/Cursor/Gemini CLI 中接入 mini-ork 的运行、学习与成本上下文
- 为多模型 agent 运行配置不同角色（规划、执行、judge）的模型 lane

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L22: mini-ork turns a goal into a planned, executed, and **verified** run across a fleet of
> L23: models: **classify → plan → execute → verify → reflect**. In `code-fix`, the main recipe for
> L79: That gives you the in-process primitives — `Crucible` (execution-anchored

## 星数曲线

```mermaid
xychart-beta
    title "SourceShift/mini-ork 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-02", "2026-12-24"]
    y-axis "stars" 33 --> 36
    line [35, 34, 35, 35]
```

2026-11-25 35 → 2026-12-24 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `c77ab0b99dcb` · [字段定义](../../DATASET.md)*
