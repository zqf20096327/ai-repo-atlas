# aaronley/video-scribe

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/aaronley/video-scribe) · 个人维护 · 中文 README

**把屏幕录像和文档照片提取为结构化文档的 Python 工具**

Video-Scribe 从任意时长的屏幕录像（MP4/MKV/MOV/WebM）、有序照片/截图集合（含 iPhone HEIC）和课程文件夹中提取 Markdown、Word（OMML 公式与 Mermaid PNG）、离线 PDF、Obsidian Vault、Notion 导入包、JSON IR 及离线检查报告。提供 Web Studio 图形界面、CLI、Windows 便携 ZIP、Docker 全栈与 MCP 服务器五种入口；流程包括零 VLM 扫描、帧预览、ROI 裁剪、跨页修复与逐块 revise 重建，VLM 调用可配置云厂商或本地运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多格式导出：Markdown/Word/PDF/Obsidian/Notion/JSON IR
- 17 个云端预设加本地 GPU 运行时（Ollama/LM Studio/vLLM/llama.cpp）与 OCR Sidecar（MinerU/PaddleOCR-VL）
- 先扫描后确认的帧选择器与 ROI 裁剪，SQLite 断点续跑避免重复 VLM 调用
- 内置 MCP 服务器，一键配置 Claude Desktop/Cursor/Windsurf/OpenCode

## 适用场景

- 把课程录屏批量转成可编辑的讲义文档
- 整理手机拍摄的板书/文档照片为结构化笔记
- 通过 AI 助手客户端调用文档提取工具

## 场景标签

`文档解析` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L13: **Video-Scribe** turns screen recordings of any length (MP4 / MKV / MOV / WebM), ordered photo or screenshot sets (
> L19: - **Zero-Tutorial Web Studio v3 (`video-scribe-studio` / `video-scribe ui`)** — 3-step visual workflow with **17 bu

## 星数曲线

```mermaid
xychart-beta
    title "aaronley/video-scribe 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c317d7444726` · [字段定义](../../DATASET.md)*
