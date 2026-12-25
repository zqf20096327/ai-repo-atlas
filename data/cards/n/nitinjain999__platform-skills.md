# nitinjain999/platform-skills

⭐ 78 · Shell · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/nitinjain999/platform-skills) · 个人维护

**面向平台工程技能的 AI 编码代理插件化手册**

将平台工程知识（Kubernetes、GitOps、Terraform、CI/CD、云运维、安全、可观测性）打包为 AI 编码代理可加载的技能集：每个技能是一个工作流，先提问再诊断、生成或审查，输出包含影响范围、验证步骤与回滚方案。v2.0.3 含 59 个命令、77 篇参考指南、39 个示例目录。通过 Claude Code 插件市场安装，或以脚本安装到 GitHub Copilot/Cursor/Codex；无代理时 references/ 与 examples/ 仍可在 GitHub 上作为普通手册阅读。插件不注册 hooks、不启动后台进程、加载时不下载任何内容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 59 个命令覆盖 Kubernetes、GitOps、安全、CI/CD、云运维、开发体验六大域
- 自然语言描述即可路由到匹配技能，无需记忆命令
- 每个输出附带影响范围（blast radius）、验证步骤与回滚计划
- 可选 platform-guardrails 插件提供 hooks 策略门控

## 适用场景

- 在含 Kubernetes 清单或 Terraform 的仓库中做上线前检查
- 排查部署后 Pod CrashLoopBackOff 等故障并生成回滚方案
- 让代理对 Terraform 模块跑 fmt/validate/lint 与安全扫描
- 团队在多个仓库统一铺开平台工程规范（TEAM_ROLLOUT.md）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: Platform Skills is a handbook for platform engineering, packaged as skills for AI coding agents. It covers Kubernet
> L15: It is for platform, DevOps, SRE and cloud engineers who work in Claude Code, GitHub Copilot, Cursor or Codex. Witho
> L91: The handbook is Markdown plus example files, in four parts:

## 星数曲线

```mermaid
xychart-beta
    title "nitinjain999/platform-skills 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-25"]
    y-axis "stars" 71 --> 79
    line [72, 73, 72, 74, 75, 76, 77, 78, 78]
```

2026-11-26 72 → 2026-12-25 78（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 low · 依据 README sha `67bd7516d403` · [字段定义](../../DATASET.md)*
