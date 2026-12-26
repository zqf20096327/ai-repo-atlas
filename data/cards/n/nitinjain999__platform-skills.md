# nitinjain999/platform-skills

⭐ 78 · Shell · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/nitinjain999/platform-skills) · 个人维护

**面向平台工程师的平台工程技能手册，供 AI 编码代理交互使用**

将平台工程手册打包为 AI 编码代理可加载的技能集：覆盖 Kubernetes、GitOps（Flux CD/Argo CD）、Terraform、GitHub Actions、AWS、Azure、供应链安全与可观测性等 59 个命令、77 篇参考指南。每个技能以工作流运行：先提问，再诊断、生成或审查，输出含影响范围、验证步骤与回滚方案。无代理时，references/ 与 examples/ 在 GitHub 上仍可作为普通手册阅读。提供 Claude Code 插件市场安装与 Copilot/Cursor/Codex 安装脚本。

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

- 59 个命令技能与 77 篇按需加载的领域参考指南
- router 技能按任务描述自动匹配并加载对应技能，描述限 300 字符以节省上下文
- 技能运行本地已有 CLI（kubectl/helm/flux/terraform/gh 等），经 Bash 工具受权限设置约束
- 插件不注册 hook、不注册 MCP 服务器、加载时不下载任何内容

## 适用场景

- 让 AI 代理审查 Kubernetes 清单、Terraform 模块与 CI 工作流的生产就绪度
- 排查部署后 Pod CrashLoopBackOff 等故障并获得验证与回滚步骤
- 对 pull request 做成本、环境漂移、SOC 2 影响与回滚可行性审查
- 无代理环境下在 GitHub 上直接阅读平台工程参考手册与示例

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L12: Platform Skills is a handbook for platform engineering, packaged as skills for AI coding agents. It covers Kubernet
> L14: It is for platform, DevOps, SRE and cloud engineers who work in Claude Code, GitHub Copilot, Cursor or Codex. Witho
> L92: The handbook is Markdown plus example files, in four parts:

## 星数曲线

```mermaid
xychart-beta
    title "nitinjain999/platform-skills 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-10", "2026-12-15", "2026-12-18", "2026-12-26"]
    y-axis "stars" 71 --> 79
    line [72, 73, 72, 74, 75, 76, 77, 78, 78]
```

2026-11-27 72 → 2026-12-26 78（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `709a2d7bc5ba` · [字段定义](../../DATASET.md)*
