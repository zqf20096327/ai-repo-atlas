# tianma-if/leeef-reader

⭐ 58 · TypeScript · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/tianma-if/leeef-reader) · [官网](https://leeefreader.org) · 个人维护 · 中文 README

**跨平台电子书阅读器：私有云加密同步与内置 MCP 供 AI 访问书库**

面向拥有本地电子书库的读者，提供 EPUB/PDF/TXT/MOBI 等格式阅读、摘录笔记与阅读统计。通过自有 S3 兼容存储或 WebDAV 实现端到端加密的多设备同步，无需账号与订阅。桌面端内置本地 MCP 服务器（官方 Rust SDK），可接入 Claude Code、Codex 等 AI agent 执行批量导入、书库整理、去重或全文检索；支持配置任意 OpenAI 兼容 API 做跨书问答、翻译与章节摘要。桌面端提供安装包，移动端经 Google Play/App Store 分发，源码用 bun/tauri 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面端内置本地 MCP 服务器，支持 AI agent 执行书库整理与全文检索
- S3 兼容存储/WebDAV 端到端加密多设备同步，无账号无订阅
- 支持 EPUB、PDF（重排+边距裁剪）、TXT、MOBI、AZW3、FB2
- 配置 OpenAI 兼容 API 实现跨书问答、段落解释、翻译与章节摘要

## 适用场景

- 把本地书库和摘录作为外部知识库供 AI agent 查询引用
- 用自有网盘在手机和电脑间加密同步阅读进度与笔记
- 让 AI agent 批量整理书库：分类上架、规范书名作者、去重
- 阅读时对段落做翻译解释或跨书提问

## 场景标签

`知识库管理` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L4:  Open-source, cross-platform ebook reader with encrypted private-cloud sync and native MCP—turning your library into
> L42: - **A two-way AI knowledge loop**: Your books and highlights form a personal knowledge base. With native MCP, exter
> L63: - **Built-in local MCP server**: Enabled automatically on desktop (can be disabled anytime)—copy the connection con

## 星数曲线

```mermaid
xychart-beta
    title "tianma-if/leeef-reader 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 34 --> 60
    line [36, 47, 52, 58]
```

2026-12-14 36 → 2026-12-18 58（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `20ebe534804e` · [字段定义](../../DATASET.md)*
