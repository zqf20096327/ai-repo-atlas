# evilmartians/agent-skills

⭐ 73 · Shell · MIT · 推送 2026-12-18 · [GitHub](https://github.com/evilmartians/agent-skills) · [官网](https://evilmartians.com/agent-skills) · 组织维护

**为 AI 编码 agent 提供可安装技能包的设计工程团队仓库**

Evil Martians 将其团队内部使用并打包的 Agent Skills 汇集于此仓库，每个技能是一个含 SKILL.md 的文件夹，格式跨 agent 通用，可装入 Claude Code、Codex、Cursor、Gemini CLI 与 GitHub Copilot。收录 6 个技能，覆盖 README 撰写、网站对 LLM 可见性、npm 安全发布流程、技能目录发布、Tailwind CSS 最佳实践、Web 视频压缩（内置 ffmpeg 脚本）。通过 npx skills 命令、Claude 插件市场、gh skill 或手动复制文件夹安装；不接受外部贡献，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个技能覆盖文档撰写、npm 安全发布、CSS 实践、视频压缩等场景
- SKILL.md 格式跨 Claude Code/Codex/Cursor/Gemini CLI/Copilot 通用
- 支持 npx skills、Claude 插件市场、gh skill、手动复制四种安装方式
- 技能可附带脚本、引用等运行时资源

## 适用场景

- 给 Claude Code 或 Codex 装入现成的领域技能
- 按 secure-npm-package 技能搭建 npm 安全发布流程
- 用 web-video 技能压缩网页视频并生成嵌入代码
- 让网站内容对 LLM 与 agent 更可读

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Agent Skills we build and use at Evil Martians, packaged so you can install them into your own AI coding agent.
> L5: A skill is a folder with a `SKILL.md` in it: a name, a description that tells the agent when to reach for it, and th

## 星数曲线

```mermaid
xychart-beta
    title "evilmartians/agent-skills 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-04", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-19"]
    y-axis "stars" 65 --> 74
    line [66, 67, 68, 69, 70, 71, 72, 73, 73]
```

2026-11-20 66 → 2026-12-19 73（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6beddd751bfc` · [字段定义](../../DATASET.md)*
