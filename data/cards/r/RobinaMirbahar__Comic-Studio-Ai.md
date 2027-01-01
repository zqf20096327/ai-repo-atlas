# RobinaMirbahar/Comic-Studio-Ai

⭐ 19 · HTML · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/RobinaMirbahar/Comic-Studio-Ai) · [官网](https://dev.to/gde/comic-studio-ai-turning-voice-text-prompts-into-4-panel-comics-with-google-ai-studio-gemini--2npc) · 个人维护

**为创作者和教育者生成多面板漫画的多 Agent 漫画生成器**

基于 FastAPI 与 Google Gemini API 的多 Agent 漫画生成服务：用户输入提示词后，经脚本、角色设定、分镜、排版等专用 Agent 链生成 1–6 格漫画，通过结构化角色档案注入每格提示词以保持角色外观一致，支持 7 种语言、6 种气泡类型、7 种画风，可导出 PDF 与小册子，另提供语音输入、图片上传与对话式润色。部署为容器化服务，支持本地运行、Docker 与 Google Cloud Run。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Agent 流水线（Scriptwriter→Character Sheet→Panel Director→Typesetter）生成漫画
- 角色记忆系统：角色档案注入每格提示词以保持跨格角色一致
- 支持 7 种语言（含阿拉伯语/乌尔都语 RTL）、7 种画风与 6 种气泡类型
- PDF 与每页两格的小册子导出（ReportLab）

## 适用场景

- 把一个创意提示词生成为带对白的完整漫画
- 上传角色图片让故事以该角色展开
- 为教学内容生成多语言漫画讲解

## 场景标签

`多智能体` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L10: Naive image prompts produce a different character face in every panel. I architected a multi-agent pipeline (Script
> L16: The entire multi-agent orchestration runs as a containerized FastAPI service on Google Cloud Run with automatic sca

## 星数曲线

```mermaid
xychart-beta
    title "RobinaMirbahar/Comic-Studio-Ai 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-01"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-12-03 18 → 2027-01-01 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `12aaf89068fc` · [字段定义](../../DATASET.md)*
