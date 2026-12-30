# LearnPrompt/goodcase

⭐ 21 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/LearnPrompt/goodcase) · [官网](https://goodcase.ai/?utm_source=goodcase-repo&utm_medium=github&utm_campaign=repo-home) · 个人维护 · 中文 README

**给 agent 用户的 AI 提示语案例合集与查询 skill 开源仓**

goodcase.ai 的开源仓，包含两样内容：一个可装入 Claude Code/Codex/Cursor 等支持 SKILL.md 的 agent 的 goodcase 查询 skill，以及从站点热门案例提取的 112 个 skill（视频 70、图像 27、网页 15）。查询走 goodcase.ai 公开接口，不需 API Key；接口不可达时回退到随包离线数据并标注数据日期。仓库同时是站点的前端开源版，clone 后 npm 安装即可本地运行，数据供给与审核后台属内部系统不含在内。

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

- 112 个从真实案例提取的 skill，附例证案例
- goodcase 查询 skill 装入后可用自然语言检索提示语案例，无需 API Key
- 接口不可达时回退到随包离线数据并标注数据日期
- 站点前端开源版，clone 即可本地运行

## 适用场景

- 在 agent 里用大白话检索 AI 视频/图像/网页提示语案例
- 为提示语工程学习查找带出处与完整提示语的样例
- 本地部署一个提示语案例站点前端

## 场景标签

`提示工程` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L7: **goodcase.ai 是 AI提示语案例合集，这是它的开源仓。**
> L29: 另一样是从 goodcase.ai 的热门案例里提取出来的 112 个 skill，在 `skills/generated`，一个 skill 一个目录，里面是一份 SKILL.md 和它的例证案例。其中视频 70 个，图像 27

## 星数曲线

```mermaid
xychart-beta
    title "LearnPrompt/goodcase 星数(近 9 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-30"]
    y-axis "stars" 13 --> 22
    line [14, 15, 16, 17, 18, 19, 20, 21, 21]
```

2026-12-01 14 → 2026-12-30 21（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `11f275aa474f` · [字段定义](../../DATASET.md)*
