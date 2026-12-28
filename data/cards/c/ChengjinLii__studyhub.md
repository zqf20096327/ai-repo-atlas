# ChengjinLii/studyhub

⭐ 18 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/ChengjinLii/studyhub) · [官网](https://study-hub.cn) · 个人维护 · 中文 README

**面向高校学生的资源共享、互助与 AI 问答平台**

基于 FastAPI + Next.js 的校园知识共享与互助平台，覆盖资料共享、经验分享、求购协作与校园集市四类场景，提供 RESTful API 与 PWA 移动端安装。AI 部分包含两个组件：Agent 提供文档知识库、RAG 与多步工具调用（借鉴 WeKnora 设计，支持 PDF/OCR 解析、Parent-Child 分层索引、BM25/向量/RRF/Rerank 检索与引用核查）；Review-Jev 采用 Qwen3Guard 与 ShieldGemma 双路架构做文字与图片内容审核，结合规则融合与人工复核。生产用 MySQL/OSS/Redis，本地可用 SQLite，提供 Docker 开发环境与脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 独立 Agent 组件：文档解析、分层索引、RAG 与多步工具调用、引用核查
- Review-Jev 内容审核：Qwen3Guard-Gen-0.6B 与 ShieldGemma 2-4B 双路分流，输出可解释结果
- PWA 手机端安装，Service Worker 缓存版本化资源
- 提供 RESTful API 与 MCP 接口说明，生产/预览/本地多套部署脚本

## 适用场景

- 高校学生上传、浏览和获取课程资料与学习笔记
- 在平台内进行二手交易与资源求购互助
- 为校园文档搭建带引用核查的知识库问答
- 对用户投稿的文字与图片进行自动化内容审核

## 场景标签

`文档问答` `RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L20: StudyHub 连接学习资料、经验分享与校园互助，围绕高校学生的学习和生活需求，提供资源共享、求购协作与校园集市服务。
> L153: ## StudyHub Agent
> L171: ## StudyHub Review-Jev

## 星数曲线

```mermaid
xychart-beta
    title "ChengjinLii/studyhub 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-22", "2026-12-24", "2026-12-28"]
    y-axis "stars" 17 --> 20
    line [18, 19, 18, 18]
```

2026-11-29 18 → 2026-12-28 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3afebf8d1ed5` · [字段定义](../../DATASET.md)*
