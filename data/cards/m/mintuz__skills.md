# mintuz/skills

⭐ 40 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/mintuz/skills) · 个人维护

**面向 Web/iOS 开发的 Claude Code、Codex、OMP 通用 Agent 技能合集**

一组可复用的开发技能（skills）、agent 与插件包（bundles），分为 core、web、typescript 等七个 bundle，同一目录结构可被 Codex、Claude Code、OMP 与 Antigravity 四种 harness 加载。核心入口 adam-mode 将请求匹配到 review、bug fix、spec、prototype 等 playbook 并委派执行；gauntlet-loop 按轮次以 critic 判定 WIN/LOSE；arena 生成多个候选并按 rubric 评判合并；creative-seed 从标签字符串派生视觉方向。通过各 harness 的 plugin marketplace 机制安装，支持 user/project 两种作用域。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一技能目录被 Codex、Claude Code、OMP、Antigravity 四种 harness 加载
- adam-mode 入口按请求匹配 playbook 并委派 adam-agent 执行
- gauntlet-loop 每轮由独立 critic 给出 WIN/LOSE/UNJUDGEABLE 判定
- arena 生成多个独立候选并按同一 rubric 评判后合并

## 适用场景

- 让编码 agent 按 playbook 完成 PR review、bug fix、spec 撰写等开发流程
- 对界面或模块做多候选生成与评判比较后再实现
- 在多轮打磨中让 critic 对照确认的标准反复评审同一产物

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L6: Reusable skills, agents and plugin bundles for software development and personal productivity. They work with Codex,
> L137: `adam-mode` is the main entry point. Invoke it as `/adam-mode`, name it in your prompt, or ask to work in Adam's s
> L182: Use `gauntlet-loop` when one artifact must reach a high bar and you expect several rounds: a screen, a flow, a vis

## 星数曲线

```mermaid
xychart-beta
    title "mintuz/skills 星数(近 7 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 36 --> 41
    line [37, 38, 39, 38, 39, 40, 40]
```

2026-11-24 37 → 2026-12-23 40（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `941d2b5cdaab` · [字段定义](../../DATASET.md)*
