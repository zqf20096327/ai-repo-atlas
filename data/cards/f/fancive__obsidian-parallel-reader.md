# fancive/obsidian-parallel-reader

⭐ 20 · JavaScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/fancive/obsidian-parallel-reader) · 个人维护 · 中文 README

**Obsidian 分栏阅读插件：右侧生成 AI 摘要卡并与原文滚动同步**

Obsidian 社区插件（TypeScript），将当前笔记分栏显示，调用 LLM 生成右侧摘要卡片：LLM 决定主题分段边界，卡片含 gist 与 bullets，通过原文锚点逐字引用（indexOf 多级回退）实现滚动同步高亮，不依赖 markdown 标题。摘要按内容 SHA-1+配置指纹缓存；支持 SSE 流式、卡片编辑/导出、8 种 UI 语言。需用户提供 API Key 或本地后端；要求 Obsidian 1.8.7+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 自适应分段，滚动同步高亮靠逐字锚点实现，不依赖标题结构
- 20+ provider 预设，含 Ollama/LM Studio 本地模型与 Claude Code/Codex CLI 后端
- 摘要按 SHA-1+配置指纹持久缓存，内容或配置变更显示 stale 提示
- 卡片可编辑、跳转源文、导出为 vault 内 Markdown 笔记

## 适用场景

- 阅读长笔记时在旁边生成摘要卡对照浏览
- 点击摘要卡快速跳转到原文对应段落
- 用本地模型离线生成笔记摘要

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L3:  Split-view reading for Obsidian — your original note on the left, AI-generated summary cards on the right, with scr
> L24: - **Adaptive segmentation** — the LLM decides natural topic boundaries. Short sections merge, long ones split. No d

## 星数曲线

```mermaid
xychart-beta
    title "fancive/obsidian-parallel-reader 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-20", "2026-12-22"]
    y-axis "stars" 19 --> 22
    line [21, 20, 20]
```

2026-11-23 21 → 2026-12-22 20（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `99d1e2054788` · [字段定义](../../DATASET.md)*
