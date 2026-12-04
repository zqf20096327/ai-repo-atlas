# munnangiraveena-beep/ship-ready

⭐ 3 · Shell · MIT · 推送 2026-10-21 · [GitHub](https://github.com/munnangiraveena-beep/ship-ready) · 个人维护

**面向 Web 应用的生产就绪审计 agent 技能**

以 agent skill 形式交付的生产就绪审计：111 项生产术语加 8 项托管平台/托管 Postgres/LLM API 场景的附加项，按项目阶段分三级（Now/Growing/Later）。编码 agent 读取仓库代码，逐条检查并以 file:line 引用证据，输出按优先级排序的修复清单；无法从代码判断的仪表盘类事项改为向用户提问。支持 Claude Code 插件安装、开放 Agent Skills 格式、以及无 agent 时用 shell 脚本直接扫描。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 119 项检查条目按项目阶段分三级动态调整
- 每条结论附 file:line 证据引用，无引用即标记 can't tell
- 遵循开放 Agent Skills 格式（SKILL.md+参考文件+脚本）
- 附 CHECKLIST.md 人工清单与 scan.sh 无 agent 扫描路径

## 适用场景

- 上线前检查 Web 应用的安全、备份、限流等缺口
- 每次发布新功能或接入 webhook 时复查生产就绪项
- 审计分支改动是否触碰生产风险项
- 无 agent 环境下用脚本跑 grep 证据并人工核对清单

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **A production-readiness audit for web apps, as an agent skill.**
> L7: Point your coding agent at a repo and it reads your code, cites `file:line` evidence for every finding, and tells yo
> L69: The skill follows the open Agent Skills format: a folder with a `SKILL.md`, reference files and a script. Copy `ski

## 星数曲线

```mermaid
xychart-beta
    title "munnangiraveena-beep/ship-ready 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-04"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-04 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `c10796ca3459` · [字段定义](../../DATASET.md)*
