# tianma-if/leeef-reader

⭐ 107 · TypeScript · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/tianma-if/leeef-reader) · [官网](https://leeefreader.org) · 组织维护

**跨平台电子书阅读器：加密私有云同步 + 内置 MCP 供 AI 访问书库**

面向拥有本地电子书库的重度读者的开源跨平台阅读器，覆盖 macOS/Windows/Linux/Android/iOS。核心功能包括 EPUB/PDF/TXT/MOBI/AZW3/FB2 格式阅读、PDF 重排、E-Ink 模式、TTS 朗读与阅读统计；书库通过用户自有的 S3 兼容存储或 WebDAV 做端到端加密同步，无需账号与订阅。摘录笔记可按书/章节实时同步到 EdgeEver、Notion、Obsidian。桌面端内置本地 MCP 服务器（默认仅 127.0.0.1，Bearer 鉴权，写操作两阶段确认），供外部 AI 代理查询全文/摘录或代管书库整理。许可证为 AGPL v3。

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

- 桌面端内置本地 MCP 服务器，支持 MCP Tools 与 leeef:// Resources，写操作走两阶段确认与审计日志
- 通过自有 S3 兼容存储/WebDAV 做端到端加密同步，零账号零订阅
- 支持 EPUB、PDF（重排）、TXT、MOBI、AZW3、FB2 多格式与 E-Ink 模式
- 摘录笔记按书/章节实时同步至 EdgeEver/Notion/Obsidian，支持 library.json 开放导出

## 适用场景

- 在自己的私有云上同步多设备书库，不依赖商业阅读平台
- 让 AI 代理批量导入、整理书架、去重并补全书籍元数据
- 写作时让 AI 从自己的书籍与摘录中检索论据和引用
- 摘录自动整理进 Obsidian/Notion 做结构化笔记复习

## 场景标签

`语音合成` `知识库管理` `文档问答` · 领域:内容生成

## 证据(README 行号)

> L4:  Open-source, cross-platform ebook reader with encrypted private-cloud sync and native MCP—turning your library into
> L78: - **Built-in local MCP server**: Enabled automatically on desktop (can be disabled anytime)—copy the connection con

## 星数曲线

```mermaid
xychart-beta
    title "tianma-if/leeef-reader 星数(近 15 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 30 --> 111
    line [36, 47, 52, 58, 60, 62, 71, 78, 81, 85, 88, 89, 96, 105, 105]
```

2026-12-14 36 → 2027-01-02 105（+69）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `361155a31dbc` · [字段定义](../../DATASET.md)*
