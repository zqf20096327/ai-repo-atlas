# Champ-X/MMA-RAG

⭐ 23 · Python · 推送 2026-11-30 · [GitHub](https://github.com/Champ-X/MMA-RAG) · [官网](https://tessmora.xiangqingping.com/) · 个人维护 · 中文 README

**自托管多模态知识库：检索文档图片音视频并带引用回答**

Tessmora 是可自托管的多模态 RAG 知识库：上传 PDF、Office、表格、图片、音频、视频后按自然语言检索，回答中的引用可打开原文、图片或视频具体镜头。问答提供 Direct、Auto、Agent 与 Pi 四种模式，Pi 为多步研究 Agent，支持补充要求、澄清与中断恢复。部署走 Docker 安装向导或源码开发，存储用 MinIO 与 Qdrant，文本问答需 DeepSeek 与 SiliconFlow 的 API 密钥；另有 Apple 芯片 Mac 桌面内测版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 多模态检索：文档按块、音视频可定位到具体镜头
- Direct/Auto/Agent 三种问答模式与 Pi 多步研究 Agent
- 检索 API、知识库 CLI 与飞书 IM/Docx/Wiki 接入
- 提供桌面端（Apple 芯片 Mac 内测）与 Web 界面

## 适用场景

- 搭建带可溯源引用的团队知识库问答
- 在文档、图片和视频中跨模态查找素材
- 比较多份材料时让 Agent 自动追加检索

## 场景标签

`文档问答` `RAG` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L11: Tessmora 是一个可自托管的多模态知识库。上传文档、表格、图片、音频或视频，用自然语言检索，并从回答中的引用打开原文、图片或视频片段。
> L23: - 常规问答提供 Direct、Auto 和 Agent 三种模式。Pi 可多轮检索、阅读原文和计算表格数据。
> L157: 完整容器安装用 Nginx 提供网页，FastAPI 处理 API 请求，Pi 研究任务在独立的 Node 进程中运行。MinIO 保存原件和派生文件，Qdrant 保存检索索引。Redis 记录上传进度，Celery work

## 星数曲线

```mermaid
xychart-beta
    title "Champ-X/MMA-RAG 星数(近 4 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-12-03", "2026-12-20"]
    y-axis "stars" 19 --> 24
    line [20, 22, 23, 23]
```

2026-11-21 20 → 2026-12-20 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `7833552581d9` · [字段定义](../../DATASET.md)*
