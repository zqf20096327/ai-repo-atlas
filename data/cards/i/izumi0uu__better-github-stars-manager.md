# izumi0uu/better-github-stars-manager

⭐ 283 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/izumi0uu/better-github-stars-manager) · [官网](https://betterstars.app) · 个人维护 · 中文 README

**把 GitHub Stars 变成可搜索、可分类管理面板的浏览器扩展**

一个基于 Chrome Manifest V3 的浏览器扩展，挂载在 GitHub Stars 页面上，提供仓库搜索、按语言/标签/状态筛选、自定义标签与私人笔记、面板布局自定义与虚拟化渲染（支持几千条记录）。可选模块包括 Watch 通知整理、Following 动态、For You 本地确定性排序推荐，以及 Cubby AI 助手（总结资料库、比较项目、提出标签建议）。数据默认存于浏览器 IndexedDB，通过 GitHub PAT 同步，支持 Secret Gist 备份；标签/笔记需用户手动确认后写入。提供 Chrome/Edge/Firefox/Opera 商店安装与本地 pnpm 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 GitHub Stars 页面内搜索、筛选、打标签、记笔记
- Watch/Following/For You 等可选工作区
- Cubby AI 助手总结资料库并提出标签建议，写入前需用户 Apply 确认
- 本地优先：核心数据存 IndexedDB，Secret Gist 备份可选

## 适用场景

- 整理上千个 GitHub Star，找回忘记收藏过什么
- 用标签和笔记建立个人仓库收藏体系
- 通过 Gist 在多设备间同步标签与笔记
- 让 AI 助手帮忙归纳和整理收藏的仓库

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L7: **把 GitHub Stars 变成一个可搜索、可分类、可持续维护的个人管理面板。**
> L147: ### 让 Cubby 帮你整理 stars 仓库 Cubby 正在工作
> L158: 在 **选项 → Cubby → AI 服务** 中选择服务和模型。以下内置服务会自动配置地址和上下文窗口，默认开启思考。
> L194: Better GitHub Stars Manager 是 Stars 页面的增强层，不是另一个平台：

## 星数曲线

```mermaid
xychart-beta
    title "izumi0uu/better-github-stars-manager 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 260 --> 285
    line [262, 264, 265, 267, 273, 272, 276, 277, 278, 279, 278, 279, 280, 281, 282, 283]
```

2026-12-03 262 → 2027-01-01 283（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `2f75343c73c8` · [字段定义](../../DATASET.md)*
