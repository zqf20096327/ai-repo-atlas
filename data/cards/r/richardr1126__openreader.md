# richardr1126/openreader

⭐ 664 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/richardr1126/openreader) · [官网](https://openreader.richardr.dev) · 个人维护

**自托管的朗读文档阅读服务器：为多格式文档生成同步高亮的 TTS 旁白与有声书**

OpenReader 是一个可自托管的开源阅读与朗读平台，读取 EPUB、PDF、TXT、MD、DOCX 文档，生成逐句/逐词同步高亮的 TTS 朗读，并支持导出 M4B/MP3 有声书。提供 macOS/Windows/Linux 桌面应用安装包、Docker 自托管部署、浏览器扩展（在原网页上收听）、内置 MCP 服务器与版本化 Public API 供外部客户端接入。TTS 支持本地 Kokoro（无 API key）、自托管 OpenAI 兼容服务及多家云端 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 EPUB/PDF/TXT/MD/DOCX 五种格式的同步朗读
- 多 TTS 后端：本地 Kokoro、自托管 OpenAI 兼容服务、云端 API
- 基于 PP-DocLayoutV3 (ONNX) 的版面感知 PDF 解析与逐词高亮
- 提供桌面应用、Docker 自托管、浏览器扩展与 Public API/MCP

## 适用场景

- 把 EPUB/PDF 文档转成带同步高亮的朗读页面收听
- 批量生成 M4B/MP3 有声书
- 自建多用户共享的朗读服务并同步阅读进度
- 让 AI 助手通过 MCP 管理书库、选声音、生成有声书

## 场景标签

`语音合成` `文档解析` · 领域:内容生成

## 证据(README 行号)

> L13: OpenReader is an open-source, self-hostable reading and narration platform for **EPUB, PDF, TXT, MD, and DOCX**. Li
> L40: - 🎯 **Multi-provider TTS** — Kokoro running locally with no API key, self-hosted OpenAI-compatible servers (Kokoro-

## 星数曲线

```mermaid
xychart-beta
    title "richardr1126/openreader 星数(近 22 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 604 --> 669
    line [609, 610, 609, 610, 612, 613, 615, 619, 621, 623, 624, 627, 630, 633, 635, 637, 638, 639, 641, 661, 664, 664]
```

2026-12-03 609 → 2027-01-02 664（+55）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5a7635a6e7c8` · [字段定义](../../DATASET.md)*
