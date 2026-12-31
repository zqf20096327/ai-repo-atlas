# richardr1126/openreader

⭐ 661 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/richardr1126/openreader) · [官网](https://openreader.richardr.dev) · 个人维护

**自托管多格式文档朗读阅读器：TTS 同步高亮与有声书导出**

基于 Next.js 的文本转语音文档阅读器，支持 EPUB、PDF、TXT、MD、DOCX 五种格式的多语言同步跟读播放。多 TTS 提供商架构：本地 Kokoro 无需 API key，或自托管 OpenAI 兼容服务器与云端 API。PP-DocLayoutV3（ONNX）做版面感知 PDF 解析，逐词高亮依赖本地音素时长或 Whisper 对齐。提供 macOS/Windows/Linux 桌面应用安装包，也支持 Docker Compose 与 Vercel 自托管，内置 MCP 服务器与 REST API，可导出 M4B/MP3 有声书。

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

- 本地 Kokoro TTS 无需 API key，另支持 OpenAI 兼容服务器与多家云 API
- PP-DocLayoutV3（ONNX）版面感知 PDF 解析与跨页拼接高亮
- 后台渐进式生成播放，缓存音频跨跳转、刷新与导出复用
- M4B/MP3 有声书导出与内置 MCP 服务器、REST API

## 适用场景

- 把 EPUB/PDF 文档转成带逐词高亮的跟读阅读
- 批量导出 M4B/MP3 格式有声书
- 自托管给多人使用的文档朗读服务
- 用录制的短样本语音朗读文档

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L13: OpenReader is an open-source, self-host-friendly text-to-speech document reader built with Next.js for **EPUB, PDF,
> L40: - 🎯 **Multi-provider TTS** — Kokoro running locally with no API key, self-hosted OpenAI-compatible servers (Kokoro-

## 星数曲线

```mermaid
xychart-beta
    title "richardr1126/openreader 星数(近 22 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31"]
    y-axis "stars" 600 --> 666
    line [605, 608, 609, 610, 609, 610, 612, 613, 615, 619, 621, 623, 624, 627, 630, 633, 635, 637, 638, 639, 641, 661]
```

2026-12-01 605 → 2026-12-31 661（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9a01a4c649a9` · [字段定义](../../DATASET.md)*
