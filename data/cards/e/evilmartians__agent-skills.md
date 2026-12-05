# evilmartians/agent-skills

⭐ 70 · Shell · MIT · 推送 2026-11-13 · [GitHub](https://github.com/evilmartians/agent-skills) · [官网](https://evilmartians.com/agent-skills) · 组织维护

**给 AI 编码代理安装的技能合集：六个 SKILL.md 专长包**

Evil Martians 维护的 agent skills 仓库，收录 6 个技能：开源 README 撰写、站点对 LLM 可见性优化、npm 安全发布流程、技能目录发布、Tailwind 最佳实践、Web 视频压缩（内置 ffmpeg 脚本）。每个技能是一个含 SKILL.md 的文件夹，格式跨代理通用。通过 npx skills add 逐个安装，支持 Claude Code、Codex、Cursor、Gemini CLI、GitHub Copilot，也可用 Claude 插件市场、gh skill 或手动复制文件夹安装。MIT 许可，不接受外部贡献。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个 SKILL.md 格式技能，跨 Claude Code/Codex/Cursor/Gemini CLI/Copilot 通用
- npx skills add 一条命令安装到指定代理，支持全局或项目级安装
- Claude Code 可通过插件市场安装；也支持 gh skill 与手动复制
- skills-visibility 技能提供 .well-known 发现索引与完整性摘要发布机制

## 适用场景

- 让编码代理按团队最佳实践撰写或审计 README 与 Tailwind CSS
- 把网站改造为对 LLM 和 AI 代理可见友好的形态
- 为 npm 包建立防供应链攻击的安全发布流程
- 压缩并嵌入网页用视频、录屏或 GIF

## 场景标签

`编码 Agent` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: Agent Skills we build and use at Evil Martians, packaged so you can install them into your own AI coding agent.
> L5: A skill is a folder with a `SKILL.md` in it: a name, a description that tells the agent when to reach for it, and th

## 星数曲线

```mermaid
xychart-beta
    title "evilmartians/agent-skills 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-04", "2026-12-05"]
    y-axis "stars" 47 --> 72
    line [51, 49, 61, 64, 65, 66, 67, 68, 69, 70, 70]
```

2026-11-02 51 → 2026-12-05 70（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c3aec966ff73` · [字段定义](../../DATASET.md)*
