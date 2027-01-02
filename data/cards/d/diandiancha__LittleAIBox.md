# diandiancha/LittleAIBox

⭐ 196 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/diandiancha/LittleAIBox) · [官网](https://littleaibox.com) · 个人维护 · 中文 README

**面向个人用户的跨平台 AI 聊天应用，浏览器本地解析文档**

以 Vite + Capacitor + Cloudflare 构建的跨平台 AI 对话应用，前端在浏览器内解析 PDF/DOCX/PPTX/XLSX 等文档、渲染 Markdown/KaTeX/Mermaid/Vega-Lite 流式内容；服务层负责模型接入、检索、会话与密钥轮换。支持 Gemini、实时联网搜索、学术检索、图像生成、双 API 密钥负载均衡与 BYOK。本仓库仅发布前端快照（MIT），后端源码、支付与生产凭据未包含，登录、云同步与模型回复需搭配另行维护的服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 浏览器端本地解析 PDF/DOCX/PPTX/XLSX/CSV，解析与发送分离
- 双 API 密钥管理：负载均衡混合模式或备份回退模式
- Mermaid/KaTeX/Vega-Lite/Markmap 渲染与 PNG/SVG 导出
- 实时网页搜索、Semantic Scholar 学术检索与图像生成模式

## 适用场景

- 在浏览器中分析论文与文档并让 AI 解答内容
- 受限网络环境下通过服务中转访问 Gemini
- 为聊天与图表内容导出 DOCX/PDF/PPTX/XLSX 文件
- 以访客模式免注册使用 AI 对话

## 场景标签

`聊天机器人` `图像生成` `文档解析` · 领域:对话与助手

## 证据(README 行号)

> L5: **A Modern, Cross-Platform AI Conversation Assistant**
> L14: LittleAIBox combines browser-side document processing, AI request orchestration and streamed rich-content rendering
> L60: > LittleAIBox is a full-stack, cross-platform AI chat application built with Vite, Capacitor and Cloudflare. Its fr

## 星数曲线

```mermaid
xychart-beta
    title "diandiancha/LittleAIBox 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-16", "2026-12-20", "2027-01-02"]
    y-axis "stars" 195 --> 214
    line [213, 202, 196, 196]
```

2026-12-04 213 → 2027-01-02 196（-17）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `dce96f994f75` · [字段定义](../../DATASET.md)*
