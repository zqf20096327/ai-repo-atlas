# lj1270998580-crypto/Agnes-help-skill

⭐ 320 · HTML · 推送 2026-12-08 · [GitHub](https://github.com/lj1270998580-crypto/Agnes-help-skill) · [官网](https://ailabing.cn/tools/agnes-creative-space/) · 个人维护 · 中文 README

**面向 AI Agent 的 Agnes AI API 非官方文档与支持 Skill**

将 Agnes AI 全模态 API（文本、图像、视频）的官方文档整合为两个文件：一份供 Agent 读取的完整 API 文档（含模型参数、价格、RPM、订阅规则），以及一个可放入 AI 工具 Skill 目录的 SKILL.md，供 Agent 自动指导接入、诊断 401/400/429/500/503 错误、排查视频排队与图像生成失败。声明非官方性质，带版本号与加载时检查更新机制，同步官方模型上下线与定价变更记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SKILL.md 可放入 AI 工具 Skill 目录，指导 Agent 自动接入与错误诊断
- 完整 API 文档整合文本/图像/视频模型参数、定价、RPM 与订阅规则
- 文件带版本号并在加载时检查 GitHub 最新 commit 提醒更新
- 按官方公告逐条同步模型上下线与定价巡检变更

## 适用场景

- 让 Claude Code/OpenClaw 等 Agent 指导我完成 Agnes API 接入
- Agent 帮我排查 401/429 等调用错误和视频排队问题
- 查询 Agnes 各模型的上下文、输出上限与计费规则

## 场景标签

 · 领域:LLM 基础设施/API 文档与接入支持

## 证据(README 行号)

> L7: 本仓库是 Agnes AI API 的**非官方帮助资源集合**，包含完整 API 文档与通用支持 Skill，帮助开发者快速接入 Agnes AI 全模态 API（文本、图像、视频）。
> L56: |`agnes-ai-api-documentation.md`|完整 API 文档|整合官方全部接口信息，供 Agent 读取（**带版本号**）|
> L63: 将 `SKILL.md` 放入你的 AI 工具 Skill 目录，即可让 Agent 自动：

## 星数曲线

```mermaid
xychart-beta
    title "lj1270998580-crypto/Agnes-help-skill 星数(近 7 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-11"]
    y-axis "stars" 314 --> 321
    line [315, 317, 316, 317, 319, 320, 320]
```

2026-11-12 315 → 2026-12-11 320（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `29f3fe703d1d` · [字段定义](../../DATASET.md)*
