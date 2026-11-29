# Lixiaoyiao/DSH-action

⭐ 67 · TypeScript · MIT · 推送 2026-10-31 · [GitHub](https://github.com/Lixiaoyiao/DSH-action) · 个人维护 · 中文 README

**在 GitHub PR/Issue/CI 中运行 DeepSeek Harness 的社区 Action**

GitHub Action 形式的社区项目，通过 @dsh 提及在 PR、Issue、失败 CI 任务中触发 DeepSeek Harness：自动 PR 审查、CI 诊断与修复建议、Issue 转实现分支与 PR。启动凭据隔离的 DSH worker，采用 Controller 校验结构化结果后发布评论或写入的控制模式（默认），另提供实验性 native 模式绑定 DSH 0.2.1-rc.2。提供 npm create dsh-action 安装器生成工作流，需配置 DEEPSEEK_API_KEY secret；仓库代码保持只读，写操作需显式授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 @dsh 评论触发对话、PR 审查、CI 诊断与 Issue→PR 流程
- 凭据隔离 worker + Controller 校验 + 延迟写入的安全控制面
- 支持 Docker 边界、运行时清单审计、run 级 DeepSeek 凭据代理
- 显式 Session 保存/恢复与 checkpoint 校验

## 适用场景

- PR 打开后自动生成审查摘要与高置信度行内发现
- CI 失败后由 @dsh 读取日志给出诊断和修复建议
- 把授权的 Issue 请求转化为已验证分支和 PR

## 场景标签

`代码审查` `编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L13: Run DeepSeek Harness directly from GitHub pull requests, issues, failed CI jobs, and maintainer-authored automation
> L19: The Action starts a credential-isolated DSH worker, validates its structured result, and lets a trusted Controller 

## 星数曲线

```mermaid
xychart-beta
    title "Lixiaoyiao/DSH-action 星数(近 12 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-29"]
    y-axis "stars" 47 --> 68
    line [50, 51, 56, 57, 48, 63, 64, 63, 64, 65, 67, 67]
```

2026-10-27 50 → 2026-11-29 67（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `f97029cd2332` · [字段定义](../../DATASET.md)*
