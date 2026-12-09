# Nikhil-creat/nexus-forge

⭐ 4 · HTML · 推送 2026-11-26 · [GitHub](https://github.com/Nikhil-creat/nexus-forge) · [官网](https://nikhil-creat.github.io/nexus-forge/) · 个人维护 · 中文 README

**集数据分析、ML 与 AI 文档问答于一体的开源网页平台**

以静态页面加 Vercel Functions 形式部署的分析工具集合，也可完全在浏览器端无服务器运行。工具涵盖 CSV 分析、异常检测、回归、聚类、日志扫描与安全功能（AES-256-GCM 加密笔记、SHA-256 指纹）。AI 问答支持三种模式：服务器端密钥（不暴露给浏览器）、浏览器端粘贴各家 API 密钥、无密钥时的内置答案。文档问答在浏览器内读取文件并用 BM25 排序段落、标注引用来源，支持 Agent 模式调用本地工具与英语/泰卢固语/印地语语音输入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种 AI 接入模式：服务器密钥、浏览器密钥、无密钥内置回答
- 浏览器内文档问答：BM25 段落排序并标注引用来源，文件不上传
- Agent 模式在 AI 不可用时按关键词路由到本地分析工具
- 支持 .docx/.pdf 等 7 种文件格式，扫描件与加密 PDF 有明确处理策略

## 适用场景

- 在浏览器里对 CSV 做分析和异常检测
- 上传文档用 AI 提问并核对引用来源
- 部署一个服务端不保存用户数据的问答站点

## 场景标签

`数据分析` `文档问答` · 领域:效率与自动化

## 证据(README 行号)

> L3: Data analytics, machine learning, AI document Q&A and security tools in one open source project.
> L11: 1. **Server key (recommended):** set one provider key in Vercel. `/api/chat` discovers the provider's live models, 
> L21: - **Documents:** upload .txt, .md, .csv, .json, .html, .docx or .pdf files (read in the browser, never uploaded). P

## 星数曲线

```mermaid
xychart-beta
    title "Nikhil-creat/nexus-forge 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-09"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-09 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `66e2234e48fe` · [字段定义](../../DATASET.md)*
