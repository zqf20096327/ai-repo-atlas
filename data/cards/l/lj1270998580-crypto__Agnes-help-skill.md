# lj1270998580-crypto/Agnes-help-skill

⭐ 320 · HTML · 推送 2026-12-03 · [GitHub](https://github.com/lj1270998580-crypto/Agnes-help-skill) · [官网](https://ailabing.cn/tools/agnes-creative-space/) · 个人维护 · 中文 README

**Agnes AI 全模态 API 的非官方文档与 Agent 支持 Skill**

本仓库是 Agnes AI API 的非官方帮助资源集合，包含一份带版本号的完整 API 文档（agnes-ai-api-documentation.md）与一个通用支持 Skill（SKILL.md）。将 SKILL.md 放入 AI 工具的 Skill 目录后，Agent 可据此指导新用户接入 Agnes API、诊断 401/400/429 等错误、排查视频排队与图像生成失败，并指导 Thinking、流式输出、工具调用等用法。Skill 声称兼容 Claude Code、Codex、OpenClaw 等工具，加载时检查 GitHub 更新。内容覆盖文本、图像、视频模型的模型名、价格、RPM 与订阅规则，且为非官方维护，口径以官方文档为准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SKILL.md 放入 Skill 目录即可让 Agent 自动完成接入指导与错误诊断
- 完整 API 文档整合官方接口信息，覆盖文本/图像/视频三模态与价格、RPM、订阅规则
- 支持版本检查与更新提醒（加载时检查 GitHub 最新 commit）
- 提供国际站、国内站及国内网络镜像三组 Base URL

## 适用场景

- 让编码 Agent（如 Claude Code）按文档接入 Agnes 全模态 API 生图、生视频
- 排查 401/400/429 等调用错误与视频排队、图像生成失败问题
- 查阅各模型价格、RPM、订阅套餐与下线迁移信息

## 场景标签

`编码 Agent` `教程课程` · 领域:编码与开发

## 证据(README 行号)

> L7: 本仓库是 Agnes AI API 的**非官方帮助资源集合**，包含完整 API 文档与通用支持 Skill，帮助开发者快速接入 Agnes AI 全模态 API（文本、图像、视频）。
> L61: 将 `SKILL.md` 放入你的 AI 工具 Skill 目录，即可让 Agent 自动：
> L54: |`agnes-ai-api-documentation.md`|完整 API 文档|整合官方全部接口信息，供 Agent 读取（**带版本号**）|

## 星数曲线

```mermaid
xychart-beta
    title "lj1270998580-crypto/Agnes-help-skill 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05"]
    y-axis "stars" 311 --> 321
    line [313, 312, 314, 315, 317, 316, 317, 319, 320, 320]
```

2026-11-02 313 → 2026-12-05 320（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `1abf062ad6df` · [字段定义](../../DATASET.md)*
