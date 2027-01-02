# tomatoparkdao/tenova-midjourney-v9-director

⭐ 5 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/tomatoparkdao/tenova-midjourney-v9-director) · [官网](https://tenova.vorvi.cn) · 组织维护 · 中文 README

**面向创作者的 Midjourney V9 Agent Skill，维护角色身份一致性**

一个面向视觉/导演工作流的 SKILL.md 格式 Agent Skill：让 Codex、WorkBuddy、Claude Code 等 agent 主机具备 Midjourney V9 提示词撰写、修复与审计的规则知识，覆盖角色资产模型、参考图角色分类、16 个剧本手册与 100 分制质量审查；授权后可引导 agent 逐步操作用户已登录的 Midjourney 网页会话。它本身不调用 API、不带模型，仅含约 0.7MB 的 Markdown/JSON 与两个标准库 Python 校验脚本；验证等级为 S（仅离线规则检查），未执行真实生成与浏览器会话验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 角色身份为硬约束、美学留白的分层提示词引擎（过约束 lint 检查）
- A01–A12 角色资产模型与 8 个控制模块、10 种参考图策略
- 17 步浏览器操作会话协议，带授权门与 GPU 预算
- 离线校验工具：包校验器、参数校验器、94 个回归用例，无第三方依赖

## 适用场景

- 为连续登场的数字演员/短剧角色保持跨角度、跨场景人脸一致
- 商业人像与产品图的多轮生成质量把控
- 分镜与室内/建筑视觉的系列化产出流程

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L3:  A director-grade Midjourney V9 Agent Skill
> L50: **It is a rules-and-knowledge skill, not a generator.** It does not call Midjourney's API, does not wrap a third-pa
> L56: |A progressive-loading skill: `SKILL.md` routes, references hold the depth|A 100 KB prompt dump that loads everythi

## 星数曲线

```mermaid
xychart-beta
    title "tomatoparkdao/tenova-midjourney-v9-director 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-31 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9be94fd2f270` · [字段定义](../../DATASET.md)*
