# Gh0st2222/PullPatrol

⭐ 3 · Rust · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/Gh0st2222/PullPatrol) · 个人维护

**Windows 桌面 GitHub 评审工具：AI 评审 PR 并驱动 agent 修复 issue**

基于 Rust/Tauri/Svelte 的 Windows 应用，管理 GitHub 仓库的 pull request 与 issue：三个相互隔离的 AI 评审器按 Works/Safe/Fits 三轴给出评审，第四个 lead 角色复核并剔除误报；可将 issue 交给 agent 在仓库副本中修复并运行检查。支持按 AGENTS.md 等文件读取仓库规则、增量评审新提交、团队共享评审结果。免费版需自带 AI key 或本地模型，Pro 版按月订阅并内置 DeepSeek 模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个隔离评审器按 Works/Safe/Fits 三灯制评审，lead 复核剔除误报
- 非 AI 的静态警示：即时下载、密钥收集、隐藏字符、删除测试等信号先于 AI 检出
- issue 可交给 agent 在独立仓库副本中修复、测试并生成报告
- 团队通过 GitHub 私有仓库共享评审，无独立服务器

## 适用场景

- 集中管理多个仓库的 PR 评审队列并快速决策
- 让 agent 自动修复 issue 并通过项目检查
- 维护者审阅外部贡献时识别提示词注入与危险脚本
- 团队协作避免重复评审同一 PR

## 场景标签

`代码审查` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: A Windows app that looks after the pull requests and issues of your GitHub repositories. AI reviewers read every cha
> L86: PullPatrol stays free with your own key. **PullPatrol Pro** is the same app with the AI included: pick a plan, and 

## 星数曲线

```mermaid
xychart-beta
    title "Gh0st2222/PullPatrol 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e27e5bef8cc3` · [字段定义](../../DATASET.md)*
