# zJay26/douyin-skills

⭐ 61 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/zJay26/douyin-skills) · 个人维护 · 中文 README

**给 Agent 技能接抖音网页操作的本地技能包**

以 Agent Skills 开放格式封装抖音网页工作流：把登录验码、关键词搜索、热点读取、发布表单填写与确认、点赞评论收藏拆成 5 个可组合的 Skill，通过结构化 JSON CLI 驱动本地 Chrome（CDP 仅监听 127.0.0.1），发布类操作需人工确认、未知结果不重试。当前实现绑定抖音平台，跨平台适配器与其他 Agent 客户端兼容为方向而非已交付能力。面向不想学 CDP 的普通操作者与 Agent 开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个可组合 Skill：auth/explore/publish/interact/env
- 本地 Chrome 隔离 profile，调试端口仅监听回环地址
- 发布需显式确认，confirmed/failed/unconfirmed 结果语义分离
- 提供 openclaw skills install 与 git clone/npm install 两种安装路径

## 适用场景

- 用自然语言让 Agent 搜索并汇总抖音公开帖子
- 自动填好发布表单后人工确认再发布
- 在本地保留登录态、不交给托管服务的前提下自动化创作者流程

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L24: `douyin-skills` is a concrete attempt to make that boundary easier to inspect and reuse. It packages intent as vers
> L152: |Skill contract|Versioned intent, steps, guardrails, and failure handling in `SKILL.md`|Any client that understand
> L159: The root `SKILL.md` follows the open Agent Skills specification, which is designed for portable, version-controlle

## 星数曲线

```mermaid
xychart-beta
    title "zJay26/douyin-skills 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-16", "2026-12-22", "2026-12-23"]
    y-axis "stars" 59 --> 63
    line [62, 61, 60, 61, 61]
```

2026-11-24 62 → 2026-12-23 61（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `54b9bfb90541` · [字段定义](../../DATASET.md)*
