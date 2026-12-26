# QwenLM/qwen-code-action

⭐ 46 · Shell · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/QwenLM/qwen-code-action) · 组织维护

**在 GitHub 仓库中集成 Qwen Code 的自动化开发工作流 Action**

一个 GitHub Action，将 Qwen Code CLI 接入仓库的 GitHub Actions 工作流。提供预构建工作流：PR 自动评审、Issue 自动分诊、可在 issue/PR 评论中 @qwencoder 调用的对话式通用助手。通过 DashScope API key 认证，支持事件触发与定时触发，可调用 gh 等外部 CLI 工具，支持 QWEN.md 项目级指令、扩展安装、Docker 隔离运行不可信输入及多种安全配置项。需 GitHub 仓库与 Qwen API key 方可使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 预构建工作流：PR 评审、Issue 分诊、对话式 AI 助手（@qwencoder 命令触发）
- 支持 QWEN.md 提供项目级上下文与指令自定义
- 工具调用扩展：可联动 GitHub CLI（gh）等外部工具
- 不可信输入可在 Docker 私有网络隔离运行，支持 OpenTelemetry 监控

## 适用场景

- 让 PR 提交后自动触发代码评审
- Issue 打开后自动分诊归类
- 在 issue/PR 评论里让 AI 解释代码改动、写单元测试、调试报错

## 场景标签

`代码审查` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5: `qwen-code-action` is a GitHub Action that integrates [Qwen Code] into your development workflow. It acts both as an
> L13: - **Automation**: Trigger workflows based on events (e.g. issue opening) or schedules (e.g. nightly).
> L98: This workflow acts as a central dispatcher for Qwen Code, routing requests to

## 星数曲线

```mermaid
xychart-beta
    title "QwenLM/qwen-code-action 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 42 --> 47
    line [43, 44, 45, 46, 46]
```

2026-11-27 43 → 2026-12-26 46（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `f06bfc2bbb3f` · [字段定义](../../DATASET.md)*
