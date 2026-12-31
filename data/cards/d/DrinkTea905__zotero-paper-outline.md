# DrinkTea905/zotero-paper-outline

⭐ 19 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/DrinkTea905/zotero-paper-outline) · 个人维护 · 中文 README

**Zotero 论文阅读插件：生成整篇总结与可跳转层级目录**

面向 Zotero 7–11 的开源插件（MIT），入库 PDF 后自动生成结构化中文整篇总结（存为子笔记）与带页码的层级目录及逐节摘要（显示在阅读器大纲栏），点击章节跳转正文并高亮当前章节。优先读取 PDF 自带书签，缺失时才调用 LLM 生成。扫描 PDF 经 MinerU OCR 识别并本地持久化缓存。支持多学科总结模板、连接测试、模型自动追新；不提供聊天窗口。以 .xpi 安装包分发，配置自动更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动与手动两种处理方式，入库后排队生成总结与目录
- 可跳转层级目录、当前章节高亮、一键导出 Markdown
- MinerU OCR 识别扫描 PDF 并本地持久化缓存
- 接入 DeepSeek、Kimi、智谱、通义、硅基流动与本地 Ollama 等多种后端

## 适用场景

- 新论文入库后自动生成中文总结供回顾引用
- 阅读扫描版论文前先做 OCR 再生成目录
- 按学科模板梳理法学、理工等不同类型论文

## 场景标签

`科研工具` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L27: > **Paper Outline** is an open-source Zotero plugin (Zotero 7 / 8 / 9 / 10 / 11, MIT license) that turns imported P
> L38: - 通读论文并生成结构化的中文整篇总结，支持按学科切换总结模板；
> L127: ### 7. 支持国内主力与本地 AI 服务

## 星数曲线

```mermaid
xychart-beta
    title "DrinkTea905/zotero-paper-outline 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-12", "2026-12-31"]
    y-axis "stars" 17 --> 20
    line [19, 18, 19, 19]
```

2026-12-02 19 → 2026-12-31 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `6df9a7f15bbc` · [字段定义](../../DATASET.md)*
