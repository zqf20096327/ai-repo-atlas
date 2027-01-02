# aayushmehta25466/Recall

⭐ 16 · JavaScript · Apache-2.0 · 推送 2026-11-12 · [GitHub](https://github.com/aayushmehta25466/Recall) · 个人维护

**本地优先的浏览器扩展：规则自动分类书签，AI 兜底**

Recall 是一款本地优先的 Chrome/Firefox/Opera 书签整理扩展（Manifest V3）：每条保存的书签先经本地规则引擎分类（自定义规则、内置域名映射、关键词评分），未匹配项归入 Uncategorized 并进入 Review 标签页手动批量处理。可选启用 AI 时，每 15 条批量发送到 OpenRouter 分类。另提供 BM25 全文搜索（模糊容错）、URL 去重、标签页分组、回收站与 JSON/CSV/HTML 导入导出。数据全部存于浏览器，无服务器、无账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两阶段分类：本地规则引擎优先，AI 仅处理剩余且需主动开启
- 规则构建器支持域名/URL/标题/关键词等多字段 AND/OR 与正则条件，最多 50 条
- BM25 全文搜索（MiniSearch），20% 模糊容错与快捷键唤起
- 支持 Chrome/Firefox/Opera 三平台，JSON/CSV/Chrome HTML 导入导出

## 适用场景

- 书签堆积太多，想自动归档到对应文件夹
- 无网络/无账户环境下管理书签分类与检索
- 自定义规则批量重新归类现有书签库

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L12:  A smart, local-first bookmark organizer. Rules-first auto-sorting with your own
> L17: Your bookmarks pile up and never get organized. Recall takes each one you save, classifies it, and files it into th
> L160: Note: bookmarks matched by domain mappings or keyword rules never touch the network. AI is a last resort, not the 

## 星数曲线

```mermaid
xychart-beta
    title "aayushmehta25466/Recall 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-04 16 → 2027-01-02 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ccc6a41d7dc6` · [字段定义](../../DATASET.md)*
