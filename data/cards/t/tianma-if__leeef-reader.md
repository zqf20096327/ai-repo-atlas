# tianma-if/leeef-reader

⭐ 88 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/tianma-if/leeef-reader) · [官网](https://leeefreader.org) · 个人维护 · 中文 README

**跨平台电子书阅读器，加密私有云同步与内置 MCP 服务器**

基于 Tauri 2 + React + Rust 的开源电子书阅读器，支持 macOS/Windows/Linux/Android/iOS。核心功能：EPUB/PDF/TXT/MOBI/AZW3/FB2 阅读与 PDF 重排、高亮批注与阅读统计；通过用户自有的 S3 兼容存储或 WebDAV 做端到端加密的多设备同步，无需账号与订阅。AI 部分：桌面端内置本地 MCP 服务器（127.0.0.1 + Bearer token + 两阶段确认），供外部 agent 管理书库、检索全文与摘录；支持配置任意 OpenAI 兼容 API 做跨书问答、翻译与章节摘要。安装方式为各平台安装包或 App Store/Google Play；开发运行需 bun。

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

- 内置本地 MCP 服务器，暴露库管理/全文检索/同步配置等工具，变更需两阶段确认并审计
- 基于用户自有 S3 兼容存储或 WebDAV 的端到端加密多设备同步
- 支持 EPUB/PDF（重排）/TXT/MOBI/AZW3/FB2，含简繁转换与 TTS 朗读
- 配置任意 OpenAI 兼容 API 做跨书问答与段落解释、翻译、章节摘要

## 适用场景

- 用自有云存储在手机与电脑间加密同步书库、进度与批注
- 让 AI agent 批量导入、整理、去重电子书书库
- 从自己的书籍和摘录中检索引用，辅助写作与决策
- 在阅读器内对选中段落做解释、翻译与章节总结

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L4:  Open-source, cross-platform ebook reader with encrypted private-cloud sync and native MCP—turning your library into
> L64: ## 3. Native MCP & AI
> L66: - **Built-in local MCP server**: Enabled automatically on desktop (can be disabled anytime)—copy the connection con

## 星数曲线

```mermaid
xychart-beta
    title "tianma-if/leeef-reader 星数(近 11 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 31 --> 93
    line [36, 47, 52, 58, 60, 62, 71, 78, 81, 85, 88]
```

2026-12-14 36 → 2026-12-26 88（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `58159c2e80a0` · [字段定义](../../DATASET.md)*
