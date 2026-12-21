# neteye-platform/cc-split-diff-view

⭐ 19 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/neteye-platform/cc-split-diff-view) · 组织维护

**为 Claude Code 提供双栏并排 diff 渲染的插件**

一个 Claude Code mod（插件），将每次 Edit 与 Write 工具产生的 diff 从单列 -/+ 列表改为左右双栏显示：删除行在左、新增行在右，各侧保留真实行号，变更词着色，长段折叠为占位行；Bash 命令更新的文件同样获得双栏 diff。颜色与语法高亮复用 Claude Code 自身的主题配置。另提供 /diffsplit 命令，在单个面板中审阅工作目录相对 HEAD 的全部未提交变更。需要 Claude Code v2.1.287 及以上，仅终端与 Desktop 应用 Code 标签页渲染。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Edit/Write/Bash 更新的文件以左右双栏显示 diff，保留真实行号
- 颜色与语法高亮读取 Claude Code 自身主题（diffRemoved/diffAdded）
- /diffsplit 面板集中审阅未提交变更，支持文件列表跳转与折叠
- 通过 neteye-platform marketplace 安装，无下载或构建步骤

## 适用场景

- 在终端中更直观地审阅 Claude Code 每次编辑的改动
- 提交前用 /diffsplit 集中检查工作目录的全部未提交变更
- 在多文件修改后逐文件跳转查看变更内容

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L6: A Claude Code mod that
> L53: - Claude Code **v2.1.287 or later** (the version that introduced mods;

## 星数曲线

```mermaid
xychart-beta
    title "neteye-platform/cc-split-diff-view 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-22 19 → 2026-12-21 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `3f43ebfd02c4` · [字段定义](../../DATASET.md)*
