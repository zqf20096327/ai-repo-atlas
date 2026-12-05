# rizukirr/no-vibe

⭐ 52 · Shell · MIT · 推送 2026-11-21 · [GitHub](https://github.com/rizukirr/no-vibe) · 个人维护

**把 AI 编码 agent 变成因材施教导师的插件**

以插件形式装入 Claude Code、Codex、opencode、Pi、Antigravity 等 AI 编码 agent，将对话式教学流程注入其中：先读取用户项目使课程贴合技术栈，用选择题探测学习者水平并询问学习偏好，从目标倒推生成可审批的章节路线图；每节含结构化讲解、带注释的示例代码、至少 3 个练习与章节检查。进度与教学偏好保存在 .no-vibe/ROADMAP.md，可跨会话续学。内置 write guard 钩子在学习模式下阻止 agent 写入项目文件（作者声明其非沙箱，部分 shell 形式可绕过）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读项目后定制课程，并用选择题与学习偏好问卷确定水平
- 从目标倒推生成含必修/选修章节的路线图，每节附讲解、注释代码与 ≥3 个练习
- 进度与教学偏好持久化于 .no-vibe/ROADMAP.md，跨会话续学
- write guard 钩子在学习模式下拦截 .no-vibe/ 之外的文件写入

## 适用场景

- 在熟悉的编码 agent 里系统学习汇编、矩阵乘法等新主题
- 让课程直接对准自己项目中的真实功能，边学边实现
- 避免 vibe coding：学习模式下防止 agent 代写项目文件

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: Turn your AI coding agent into a tutor. It teaches you, learns your level and adapts to you.
> L5: Works with Claude Code, Codex, opencode, Pi and Antigravity.

## 星数曲线

```mermaid
xychart-beta
    title "rizukirr/no-vibe 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-11", "2026-11-18", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 43 --> 53
    line [44, 46, 48, 49, 50, 51, 52, 52]
```

2026-11-02 44 → 2026-12-05 52（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `2bc3d7feea59` · [字段定义](../../DATASET.md)*
