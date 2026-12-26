# notoriouslab/vault-curate

⭐ 165 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/notoriouslab/vault-curate) · [官网](https://community.obsidian.md/plugins/vault-curate) · 个人维护 · 中文 README

**给 Obsidian 用户的本地语义检索与笔记关联发现插件**

面向 Obsidian 的本地优先插件：语义搜索（关键词+语义+模糊标题三路合并排序）、在 Canvas 上生成语义关系图与两笔记间的语义路径、按链接与新鲜度做 Hot/Cold 分层来重新呈现久未触碰的笔记。内置约 110 MB 嵌入模型，默认全部本地运行、无需 API key；可切到 Ollama 或 OpenAI 兼容服务处理其他语言；AI 整理功能默认关闭、手动触发。桌面端建索引，移动端经 iCloud/Obsidian Sync/Syncthing 同步后直接搜索，支持繁体转简体的内部匹配。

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

- 关键词+语义+模糊标题三路搜索合并排序，结果定位到匹配段落
- Canvas 关系图区分'语义相近但未链接'（紫边）与已链接（灰边），一键转为 wikilink
- Hot/Cold 分层与 Discover 主动发掘久未使用的相关笔记
- 内置中文模型针对人名、专有名词与口语表达，繁体库内部转简体匹配

## 适用场景

- 想不起当年用词时按意思找回笔记
- 让插件建议没手动链接过的相关笔记并一键成链
- 定期发掘长期未打开的旧笔记
- 手机/平板直接搜索桌面端建好的索引

## 场景标签

`知识库管理` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L14: Semantic search and connection-finding for your Obsidian notes, strong on Chinese/CJK · semantic search · relation 
> L33: - **Nothing leaves your machine by default.** Everything runs on your own computer: the model is about 110 MB and d
> L42: 1. **Find**: semantic search that finds notes even when you phrase it differently, and shows the passage that match

## 星数曲线

```mermaid
xychart-beta
    title "notoriouslab/vault-curate 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-26"]
    y-axis "stars" 162 --> 166
    line [164, 163, 164, 165, 165]
```

2026-11-27 164 → 2026-12-26 165（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7d473f3adb49` · [字段定义](../../DATASET.md)*
