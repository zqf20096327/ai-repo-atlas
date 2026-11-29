# imoling/iml-markdown-editor

⭐ 60 · TypeScript · MIT · 推送 2026-11-03 · [GitHub](https://github.com/imoling/iml-markdown-editor) · [官网](https://github.com/imoling/iml-markdown-editor/releases/latest) · 个人维护 · 中文 README

**本地 AI 的 Markdown 笔记编辑器：转写、问答、生图不出本机**

基于 Electron 的本地 Markdown 编辑器，笔记以普通 .md 文件存放，兼容 Obsidian 链接与属性语法。AI 功能全部可在本机完成：编辑器托管 llama.cpp 运行时并按需下载 GGUF 模型（对话、BGE 嵌入、SenseVoice 转写、stable-diffusion.cpp 生图），按内存调度多模型启停，请求只发往 127.0.0.1。也可接入 Ollama / LM Studio 或云端 API。提供 macOS / Windows 安装包，另有去 AI 的 Tauri 轻量版。安装包未做 Apple 公证。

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

- 四样本机模型一键装齐，按内存灵活调度启停
- 实时转写（sherpa-onnx + SenseVoice）与声纹区分说话人，全程离线
- 问你的笔记：向量召回 + 字面重排，答案标注出处可跳转
- 兼容 Obsidian 链接/嵌入/属性，Claude Code 等 Agent 改动实时跟随

## 适用场景

- 开会听课时实时转写成笔记并整理纪要
- 在笔记库中用自然语言问答，答案带出处
- 写到一半说一句话就在正文里生成本地图片
- 从 Obsidian / Typora 无损迁移笔记库

## 场景标签

`知识库管理` `文档问答` `语音识别` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L14: 本地 Markdown 编辑器，为长期写作和记笔记设计。界面只保留必要的东西：左边一棵笔记库树，中间一页纸，其余交给快捷键、斜杠菜单和侧边栏。笔记就是普通的 `.md` 文件，放在你自己的文件夹里，随时可以用别的工具打开。
> L16: **写作助手、问你的笔记、实时转写、本机生图 —— 四件事全在这台电脑上完成**，模型用到才下载，笔记和声音都不出门。
> L202: ### ✨ 轻量 AI 辅助（可选）

## 星数曲线

```mermaid
xychart-beta
    title "imoling/iml-markdown-editor 星数(近 12 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-26", "2026-11-29"]
    y-axis "stars" 46 --> 62
    line [50, 51, 52, 53, 47, 55, 56, 57, 59, 61, 60, 60]
```

2026-10-27 50 → 2026-11-29 60（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `70d9ae34b69d` · [字段定义](../../DATASET.md)*
