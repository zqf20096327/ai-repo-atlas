# izumi0uu/better-github-stars-manager

⭐ 278 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/izumi0uu/better-github-stars-manager) · [官网](https://betterstars.app) · 个人维护 · 中文 README

**GitHub Stars 页面内的标签笔记筛选管理扩展**

Chrome MV3 浏览器扩展，挂载在 GitHub Stars 页面，提供搜索（仓库名、描述、topics、私人笔记）、组合筛选（语言/标签/owner）、排序、自定义标签与笔记、面板布局自定义与虚拟化渲染。核心数据存于浏览器本地 IndexedDB，通过 GitHub Classic PAT 同步；可选启用 Watch 通知、Following 动态、For You 本地确定性排序推荐与 Secret Gist 笔记同步。Cubby AI 助手为可选功能，负责总结资料库、比较项目、给出标签建议并经用户确认后写入。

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

- Stars 页面内搜索、组合筛选、排序与虚拟化列表
- 自定义标签、私人笔记与基于 topics 的 Auto Tags
- 可选 Watch/Following/For You/Secret Gist 同步工作区
- 可选 Cubby AI：资料库总结、项目比较与标签建议（写入需用户确认）

## 适用场景

- 整理几千条 star 记录并找回遗忘的项目
- 用标签和笔记维护个人收藏面板
- 通过 Gist 在多浏览器间同步收藏笔记
- 让 AI 助手帮忙归纳和给收藏打标签

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L9: 直接在 GitHub Stars 页面搜索、筛选、添加标签和笔记。需要时再启用 Watch、Following、For You、Secret Gist 同步和 Cubby AI等功能。
> L154: - **整理标签**：提出有依据的标签建议；全库 **Organize** 会先完成只读分析，再交给你 Review
> L174: |Cubby 对话、恢复记录和产物|IndexedDB|你配置的 AI 服务|可选|

## 星数曲线

```mermaid
xychart-beta
    title "izumi0uu/better-github-stars-manager 星数(近 15 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 253 --> 280
    line [255, 258, 259, 260, 261, 262, 264, 265, 267, 273, 272, 276, 277, 278, 278]
```

2026-11-22 255 → 2026-12-21 278（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `a35ed8ddbce9` · [字段定义](../../DATASET.md)*
