# cmpadden/pi-diff-review

⭐ 18 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/cmpadden/pi-diff-review) · [官网](https://pi.dev/packages/pi-diff-review) · 个人维护

**给 pi 用户的嵌入式 AI 代码审查扩展**

pi 编码代理的扩展，在 pi 内提供代码审查与解释界面：/diff 命令支持审查未暂存/暂存改动、分支或 commit 范围、单文件 pathspec，参数透传给 git diff；支持按 turn 标记已审查代码块、行内评论并回传给 pi，评论按会话缓存并在 repo 本地工作区存储持久化；? 键触发当前代码块的 AI 生成解释，a 键对代码块或文件提问。要求 pi 1.5.2 或更新的 1.x 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /diff 支持 unstaged/staged/commit 范围/单文件 pathspec 审查，参数透传 git diff
- 代码块级 AI 解释（?）与行内提问（a）
- 评论按会话缓存，并持久化到 repo 本地工作区存储，含 stale/orphaned 状态提示
- --turn-based 实验模式以 M 标记已审查代码块

## 适用场景

- 在 pi 会话中直接审查当前未提交的改动并留评论
- 将 AI 生成的解释叠加到 diff 代码块帮助理解
- 审查分支相对 main 的改动范围

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3:  Embedded code reviews and explanations directly within pi.
> L9: Requires pi 1.5.2 or newer within the 1.x release line.
> L105: - `?` toggles an AI-generated explanation for the current hunk

## 星数曲线

```mermaid
xychart-beta
    title "cmpadden/pi-diff-review 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-24 18 → 2026-12-23 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `0d8815058174` · [字段定义](../../DATASET.md)*
