# tianma-if/leeef-reader

⭐ 105 · TypeScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/tianma-if/leeef-reader) · [官网](https://leeefreader.org) · 个人维护 · 中文 README

**开源跨平台电子书阅读器，支持加密私有云同步与本地 MCP 接入 AI**

覆盖 macOS/Windows/Linux/Android/iOS 的电子书阅读器，支持 EPUB、PDF（含重排）、TXT、MOBI、AZW3、FB2 等格式，提供摘录、引文卡片、阅读统计与 TTS 朗读。同步侧通过用户自有的 S3 兼容存储或 WebDAV 实现端到端加密的私有云同步，无需账号。AI 侧内建本地 MCP 服务器（仅监听 127.0.0.1，Bearer token 鉴权），外部 AI agent 可经两阶段确认流程执行批量导入、书库整理等操作，或查询全文与摘录作为写作的外部知识；亦可配置 OpenAI 兼容 API 做跨书问答、翻译与章节总结。许可证为 AGPL v3。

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

- 内建本地 MCP 服务器，支持 MCP Tools 与 leeef:// Resources
- S3 兼容存储或 WebDAV 的端到端加密私有云同步，无账号
- 支持 EPUB/PDF/TXT/MOBI/AZW3/FB2 格式与 E-Ink 模式、TTS
- 所有变更操作采用两阶段确认（confirm_write → apply_write）并记录审计日志

## 适用场景

- 把自有书库接入 AI agent 做批量整理与去重
- 跨设备加密同步书籍、进度与笔记且不依赖平台账号
- 让 AI 基于个人藏书与摘录检索引用辅助写作
- 在 E-Ink 设备或移动端离线阅读多格式电子书

## 场景标签

`知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L4:  Open-source, cross-platform ebook reader with encrypted private-cloud sync and native MCP—turning your library into
> L44: - **A two-way AI knowledge loop**: Your books and highlights form a personal knowledge base. With native MCP, exter
> L66: - **Built-in local MCP server**: Enabled automatically on desktop (can be disabled anytime)—copy the connection con

## 星数曲线

```mermaid
xychart-beta
    title "tianma-if/leeef-reader 星数(近 14 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 30 --> 111
    line [36, 47, 52, 58, 60, 62, 71, 78, 81, 85, 88, 89, 96, 105]
```

2026-12-14 36 → 2027-01-01 105（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b439e0edff4b` · [字段定义](../../DATASET.md)*
