# Try-Pro/try-professional

⭐ 4 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Try-Pro/try-professional) · 个人维护

**把多 agent 组织成公司层级来分工完成任务的框架**

一个把 agent 按公司结构组织的编排框架：用户对 CEO agent 下达任务，经理拆分工作，worker agent 用 shell、git、gh、文件与网页等真实工具执行，QA 与经理检查后由 CEO 回报。每个角色持有独立记忆与技能，技能从 GitHub 获取并在使用前校验。支持 Claude Code、Codex、Antigravity 及自研引擎（任意 OpenAI 兼容 key）四种运行时并可按角色混用。需要人工审批公司设计与对外动作；对外产出（如 PR、邮件）有结果追踪与审计日志。一次性简单任务作者建议用单 agent，层级结构花费更多 token。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- CEO/经理/worker/QA 的公司层级多 agent 编排，每个角色有独立记忆与技能
- 支持 Claude Code、Codex、Antigravity、自研引擎四种运行时按角色混合配置（trypro.yaml）
- 对外动作进入 held 队列等待人工审批，提供审计日志与结果追踪（accepted/rejected 等判定）
- 定时任务调度（trypro schedule）与 standing rule 机制

## 适用场景

- 把一个业务需求交给自动设计的多角色 agent 公司分工完成
- 让多模型按角色协作：如 Claude 协调、Gemini 查 bug、GPT 修复
- 需要审计追踪与人工审批的自动化对外操作（PR、issue、回复客户）
- 在终端或 Telegram 上以自然语言驱动一个持久记忆的 agent 团队

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L8: **An agent, but a company.** You talk to the CEO. Managers split the work, workers do it with real tools, QA and man
> L12: You say what you want, and a company is designed for it: departments, roles, and skills from GitHub that are checke
> L19: **They can be mixed, role by role.** Say a company coordinates in Claude Code, its researchers look for bugs with G

## 星数曲线

```mermaid
xychart-beta
    title "Try-Pro/try-professional 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-09", "2026-12-10"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-06 3 → 2026-12-10 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `080105197555` · [字段定义](../../DATASET.md)*
