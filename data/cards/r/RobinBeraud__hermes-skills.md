# RobinBeraud/hermes-skills

⭐ 15 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/RobinBeraud/hermes-skills) · 个人维护

**为 Hermes Agent 提供 85+ 个经 CI 验证的开源技能库**

面向 Nous Research 的 Hermes Agent 的开源技能集合：技能以 SKILL.md Markdown 文件形式分发，放入 ~/.hermes/skills/ 即为 agent 提供与外部服务交互的知识与代码模式。每个技能在 CI 中经过验证，通过 `hermes skills inspect/install` 一条命令完成预览与安装（带安全扫描与确认提示）。技能覆盖内容创作审查（拼写/语气/可读性检查）、SEO 审计、播客与字幕处理、服务器与 Docker 配置审计、CSV 分析等类别，MIT 许可，接受 PR。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 85+ 可安装技能，每项经 CI 验证
- 一条命令安装：hermes skills install <repo>/<category>/<skill>
- 技能为 SKILL.md Markdown 文件，放入 ~/.hermes/skills/ 即生效
- 安装前提供 inspect 预览，带安全扫描与确认提示

## 适用场景

- 为 Hermes Agent 添加内容创作与文案审查类技能
- 给 agent 增加服务器健康检查、备份验证等运维技能
- 扩展 agent 的 SEO 审计与 newsletter 生成能力

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L4:  Open-source skills for Hermes Agent. One command to install, every skill validated in CI, MIT licensed.
> L36: Skills are Markdown files that give Hermes contextual knowledge and reusable code patterns to interact with externa

## 星数曲线

```mermaid
xychart-beta
    title "RobinBeraud/hermes-skills 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-14", "2026-12-15", "2026-12-30", "2026-12-31"]
    y-axis "stars" 10 --> 16
    line [11, 12, 13, 14, 15, 15]
```

2026-12-02 11 → 2026-12-31 15（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `f95ff079378b` · [字段定义](../../DATASET.md)*
