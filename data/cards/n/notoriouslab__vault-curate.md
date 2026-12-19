# notoriouslab/vault-curate

⭐ 165 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/notoriouslab/vault-curate) · [官网](https://community.obsidian.md/plugins/vault-curate) · 个人维护 · 中文 README

**Obsidian 本地优先语义搜索插件：找笔记、连笔记、找回遗忘笔记**

面向 Obsidian 用户的知识管理插件，三大功能开箱即用：混合语义搜索（关键词+语义+模糊标题三路合并排序，展示命中段落）、Canvas 关系图与语义路径（呈现未手动链接的笔记关联，紫色边）、Hot/Cold 分层与 Discover 主动浮现长期未读笔记。内置约 110 MB 中文模型，桌面端建索引、移动端直接搜索，默认数据不出本机、无需 API key。AI curation（生成描述与标签、主题 MOC）默认关闭、手动触发；每条关联建议均需用户确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 关键词+语义+模糊标题三路搜索合并排序，支持 60,000 字符长笔记全文索引
- Canvas 关系图标注紫色边（语义近但未链接）与语义路径（最弱跳判定）
- Hot/Cold 分层与 Discover 按最近焦点主动浮现冷笔记
- 内置中文模型，繁体库自动繁转简匹配，存储保持繁体

## 适用场景

- 想不起当时用词也能按含义搜回自己的笔记
- 让插件找出从未手动链接但语义相关的笔记并一键转 wikilink
- 在手机上直接搜索桌面端建好的索引
- 为长期遗忘的冷笔记生成主题 MOC

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L14: Semantic search and connection-finding for your Obsidian notes, strong on Chinese/CJK · semantic search · relation 
> L42: 1. **Find**: semantic search that finds notes even when you phrase it differently, and shows the passage that match
> L53: Search by meaning, not just literal characters. Three searches run at once and merge into one ranking:

## 星数曲线

```mermaid
xychart-beta
    title "notoriouslab/vault-curate 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-19"]
    y-axis "stars" 162 --> 166
    line [163, 164, 163, 164, 165, 165]
```

2026-11-20 163 → 2026-12-19 165（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4cb182f96d36` · [字段定义](../../DATASET.md)*
