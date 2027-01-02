# yuhhhong/codex-plugin-agy

⭐ 10 · JavaScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/yuhhhong/codex-plugin-agy) · 个人维护 · 中文 README

**Antigravity 插件：调用本机 Codex CLI 做代码审查与任务委派**

面向 Antigravity（AGY）用户的插件，把本机 Codex CLI 接入编辑器工作流：提供标准只读代码审查、可定向追问的对抗式审查、把调查/修复任务委派给 Codex、后台任务状态管理与安装环境检查共六项 skill，并附带 codex-companion.mjs 命令行直接调用。架构上仅用 rules+skills 布局、不注册自定义 agent，从而保持在 Antigravity 默认配额费率。项目自 openai/codex-plugin-cc 移植并针对 Antigravity 独立演化。运行依赖 Node.js 18.18+ 与已登录的 Codex CLI。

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

- 六项 skill：标准审查/对抗式审查/任务委派/后台任务管理/环境检查/GPT-5.4 提示参考库
- 共享 codex app-server broker，支持空闲自动关闭与后台 worker
- 多仓库与 Git worktree 编辑支持（--add-dir/--cwd）
- 纯 rules+skills 布局，不注册自定义 agent 以避开更高配额倍率

## 适用场景

- 在 Antigravity 里对未提交改动或分支 diff 发起 Codex 只读审查
- 把调试、修复类任务后台委派给 Codex 并跟踪结果
- 检查本机 Codex CLI 安装与登录状态

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: Use your local Codex CLI from inside **Antigravity (AGY)** for code reviews, adversarial design reviews, or delegate
> L12: - **`codex-review`** skill for standard read-only Codex code review (working tree or branch diff)
> L23: - **Codex CLI** with `codex app-server` support (`npm install -g @openai/codex`)

## 星数曲线

```mermaid
xychart-beta
    title "yuhhhong/codex-plugin-agy 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 11
    line [3, 4, 5, 9, 10, 10]
```

2026-12-04 3 → 2027-01-02 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `398585fbf2e1` · [字段定义](../../DATASET.md)*
