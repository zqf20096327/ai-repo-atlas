# lj1270998580-crypto/Agnes-help-skill

⭐ 323 · HTML · 推送 2026-12-31 · [GitHub](https://github.com/lj1270998580-crypto/Agnes-help-skill) · [官网](https://ailabing.cn/tools/agnes-creative-space/) · 个人维护 · 中文 README

**给开发者的 Agnes AI API 非官方文档与 Agent 支持 Skill**

非官方维护的 Agnes AI 全模态 API 帮助资源，包含一份整合官方接口的 API 文档（文本/图像/视频模型、端点、定价、订阅配额）和一个 SKILL.md 通用支持 Skill；将 Skill 放入 AI 工具的 Skill 目录后，Agent 可指导用户完成接入、诊断 401/400/429 等错误、排查图像视频生成问题。文件带版本号，SKILL.md 每次 Agent 加载时检查 GitHub 最新 commit 并提醒更新。限制：文档为第三方巡检同步，可用性与计费以官方控制台为准。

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

- 完整 API 文档与 SKILL.md 双文件，供 Agent 读取
- SKILL.md 被加载时自动检查 GitHub 最新 commit 提醒更新
- 覆盖文本、图像、视频模型接入与错误诊断指引
- 兼容 OpenClaw / Claude Code / Codex / Hermes 等多工具

## 适用场景

- 让 Agent 指导我完成 Agnes AI 的接入配置
- 用 Agent 自动诊断 API 报错和视频排队问题
- 查阅 Agnes 各模态模型的参数、价格与 RPM 配额

## 场景标签

 · 领域:LLM 生态/文档与知识

## 证据(README 行号)

> L7: 本仓库是 Agnes AI API 的**非官方帮助资源集合**，包含完整 API 文档与通用支持 Skill，帮助开发者快速接入 Agnes AI 全模态 API（文本、图像、视频）。
> L66: |`agnes-ai-api-documentation.md`|完整 API 文档|整合官方全部接口信息，供 Agent 读取（**带版本号**）|
> L73: 将 `SKILL.md` 放入你的 AI 工具 Skill 目录，即可让 Agent 自动：

## 星数曲线

```mermaid
xychart-beta
    title "lj1270998580-crypto/Agnes-help-skill 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 319 --> 324
    line [320, 321, 322, 323, 323]
```

2026-12-04 320 → 2027-01-02 323（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `b7305230aa78` · [字段定义](../../DATASET.md)*
