# ahmedfahim21/FilDOS

⭐ 10 · TypeScript · MIT · 推送 2026-10-30 · [GitHub](https://github.com/ahmedfahim21/FilDOS) · [官网](https://fildos.ahmedfahim.dev) · 个人维护

**本地运行的 AI 原生文件浏览器：语义搜索、文件对话与知识图谱**

面向个人电脑的开源 AI 文件浏览器，在 Electron 桌面端整合传统文件管理与本地 AI 能力：语义搜索由 EmbeddingGemma 2 在 ONNX Runtime CPU 上生成嵌入实现；助手聊天基于 node-llama-cpp 本地 LLM，可 @file/#folder 引用数据并执行文件操作（删除进回收站、可恢复）；Canvas 以 GPU 渲染由嵌入相似度、实体抽取与时间会话构建的知识图谱；另支持统一窗口浏览 Google Drive、Dropbox、OneDrive、S3、IPFS。当前处于 beta，提供 macOS/Linux 打包版，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- EmbeddingGemma 2 端上嵌入，文本/PDF/DOCX/图片/音视频按内容语义检索
- 本地 LLM（llama.cpp）对话文件，可执行文件操作且操作可恢复
- GPU 渲染的知识图谱 Canvas 与云盘（Drive/Dropbox/OneDrive/S3/IPFS）统一浏览
- 内置本地模型目录（Llama/Qwen/Gemma/Phi/Mistral/DeepSeek 等），支持导入 Hugging Face GGUF

## 适用场景

- 在本地按语义查找照片、文档而无需上传云端
- 与文档对话并让助手执行移动/重命名/删除文件
- 查看文件之间的知识图谱以了解工作关联

## 场景标签

`语义搜索` `知识图谱` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5:  FilDOS is an Open-Source AI-native File Browser for your PC. Search by meaning, chat with your documents, and see h
> L44:  Text, PDFs, DOCX, pictures, audio, and video are indexed with one on-device
> L49: - **Chat with your files.** An on-device LLM (llama.cpp) that can `@file` and

## 星数曲线

```mermaid
xychart-beta
    title "ahmedfahim21/FilDOS 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-25 10 → 2026-12-26 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0410d15498a4` · [字段定义](../../DATASET.md)*
