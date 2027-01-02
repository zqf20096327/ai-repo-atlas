# ItQianChen/dsh-github-flow

⭐ 30 · JavaScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/ItQianChen/dsh-github-flow) · [官网](https://github.com/ItQianChen/dsh-github-flow/releases) · 个人维护 · 中文 README

**给 DeepSeek Harness 提供操作 GitHub 的 Agent 工具集插件**

面向 DeepSeek Harness 的插件，复用宿主机 gh 登录凭据（无需另存 GitHub Token），注册 19 个领域工具共 107 个 action，覆盖 PR、Issue、Actions、Release、Secret、仓库检索、Codespaces 与 Agent Skills 等操作。合并/关闭/删除等写操作执行前经审核弹窗并在本地留操作记录，可按仓库与 action 覆盖或关闭。提供任务级原语 github_task、Slash 指令与 Web 全景工作台；依赖宿主 DSH ≥ 0.2.2-rc.5 与已登录的 GitHub CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个领域工具 / 107 个 action，复用宿主机 gh 凭据
- 写操作执行前人工审核 + 本地操作记录，可按仓库/action 精细配置
- github_task 原语一次调用返回裁剪后的结论包（review_pr/diagnose_ci/prepare_release）
- CI 失败日志按测试框架锚点萃取失败块，控制 Token 溢出

## 适用场景

- 让 Agent 帮我创建 PR、审查代码差异并合并
- 让 Agent 定位 CI 失败步骤并修复代码
- 用自然语言管理 Issue、发版说明与仓库密钥
- 在 DSH 内置工作台集中查看 PR 门禁与流水线状态

## 场景标签

`工作流自动化` `Agent 框架` `代码审查` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9:  让 DeepSeek Harness Agent 拥有操作 GitHub 的原生手和脚，为人机协作打造沉浸式 GitHub 工作台。
> L10:  复用宿主机 <code>gh</code> 登录凭据，无需在插件配置中另存 GitHub Token。提供 19 大领域 Agent 核心工具（107 个 action，覆盖 PR 审查、Issue 跟踪、Actions、Rel

## 星数曲线

```mermaid
xychart-beta
    title "ItQianChen/dsh-github-flow 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-31", "2027-01-02"]
    y-axis "stars" 22 --> 31
    line [23, 24, 25, 26, 27, 28, 29, 30, 30]
```

2026-12-03 23 → 2027-01-02 30（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `3065064fd4b7` · [字段定义](../../DATASET.md)*
