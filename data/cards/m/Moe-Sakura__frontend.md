# Moe-Sakura/frontend

⭐ 30 · TypeScript · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/Moe-Sakura/frontend) · [官网](https://www.searchgal.top) · 个人维护 · 中文 README

**面向 Galgame 玩家的多站资源聚合搜索前端**

基于 React 19 + TypeScript 的 Galgame 聚合搜索前端，通过 Cloudflare Workers 后端并行搜索多个资源站点，以 SSE 流式展示结果，并自动标注资源获取方式（直接下载、需登录、BT/磁力等 11 类）。集成 VNDB 显示游戏详情与截图，提供手动触发的 AI 翻译、Artalk 评论、随机背景、PWA。需 Node.js 26 + Bun 1.4，搜索功能依赖 SearchGal 后端仓库；AGPL-3.0-only 许可，2026-12-18 起授权有变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 整合多个 Galgame 资源站点的并行聚合搜索，SSE 流式展示
- 11 类资源特性自动标注（NoReq/Login/BTmag/magic 等）
- 集成 VNDB API 显示游戏详情，30 分钟结果缓存
- 作品介绍、标签与语录的手动 AI 翻译（CHOOSEC API）

## 适用场景

- 一处搜索多个 Galgame 资源站并查看获取门槛标注
- 查询游戏封面、截图、时长与角色信息
- 阅读外文简介时手动翻译介绍和标签

## 场景标签

 · 领域:游戏资源/搜索工具

## 证据(README 行号)

> L14: - 🎮 **聚合搜索** - 整合多个 Galgame 资源站点的搜索结果
> L18: - 🤖 **AI 翻译** - 在作品介绍中手动翻译简介、标签和语录

## 星数曲线

```mermaid
xychart-beta
    title "Moe-Sakura/frontend 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-30", "2026-12-06", "2026-12-19"]
    y-axis "stars" 26 --> 31
    line [27, 28, 29, 30, 30]
```

2026-11-20 27 → 2026-12-19 30（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `a0bbf79ebcd8` · [字段定义](../../DATASET.md)*
