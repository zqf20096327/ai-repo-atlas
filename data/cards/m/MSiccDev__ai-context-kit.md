# MSiccDev/ai-context-kit

⭐ 13 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/MSiccDev/ai-context-kit) · 个人维护

**为开发者提供跨 LLM 平台的上下文文件与技能工作流框架**

以 AGENTS-first、skills-first 方式组织的上下文与工作流框架：包含用户个人上下文模板、项目级 AGENTS.md 模板、会话规范（Spec v2.0.0）与 skills/ 目录下的创建、校验、治理及实现循环工作流。技能以 SKILL.md 文件形式编写，通过粘贴、上传或 #file: 引用等方式加载到 Claude Projects、VS Code Copilot Chat、ChatGPT、本地 API 等平台的会话中；含 ack-session 状态控制与显式权威顺序。仓库通过 npm 提供安装器，声明供应商中立但注明不同平台效果可能有差异。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分层上下文：个人用户上下文 + 项目 AGENTS.md 构成完整工作区配置
- skills/ 目录提供 18 个可复用技能，含 create/validate/实现循环（ack-loop-01 至 ack-loop-05）
- 会话状态模型支持角色/阶段/风格/交互模式（advisory、pair、driver）的显式切换
- 技能调用方式覆盖 Claude、VS Code Copilot、ChatGPT、本地 API 等平台

## 适用场景

- 让 AI 助手记住我的技术栈与工作偏好，减少每次会话的重复说明
- 为多个项目统一生成和校验 AGENTS.md 上下文文件
- 在团队开发流程中用技能工作流规范化实现、评审与提交环节

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L4: > **Purpose:** An AGENTS-first, skills-first framework for maintaining consistent, context-aware AI collaboration ac
> L13: - `specs/context_aware_ai_session_spec.md` is the normative source of truth for the full session model.
> L29: - **Skill workflows in `skills/`** – Canonical create/validate/governance operational logic

## 星数曲线

```mermaid
xychart-beta
    title "MSiccDev/ai-context-kit 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-03 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6f7bf598952d` · [字段定义](../../DATASET.md)*
