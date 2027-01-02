# diandiancha/LittleAIBox

⭐ 196 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/diandiancha/LittleAIBox) · [官网](https://littleaibox.com) · 个人维护 · 中文 README

**无需注册的跨平台 AI 聊天应用：本地解析文档+流式富内容渲染**

以 Vite、Capacitor 与 Cloudflare 构建的跨平台 AI 对话应用：浏览器端解析 PDF/DOCX/PPTX/XLSX 等文档，渲染 Markdown、KaTeX、Mermaid、Vega-Lite 与思维导图，支持联网搜索、学术检索（Semantic Scholar 接口）、图像生成、双 API Key 负载均衡与多语言界面（7 种语言）。仓库仅发布前端快照与部分核心机制；登录、云同步、搜索与模型回复依赖作者另行维护的服务端，其源码、支付与生产凭证不在仓库内。项目声明用于教学与研究目的。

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

- 浏览器端解析 PDF/DOCX/PPTX/XLSX/XLS/CSV，本地解析与网络发送分离
- 双 API Key 管理：混合模式（负载均衡）与单模式（备份回退）
- Mermaid/Vega-Lite 图表渲染与 PNG/SVG 导出，Canvas 工作台支持 HTML/React/Vue 等卡片预览
- Web/PWA 与 Capacitor 原生适配器，7 种语言界面

## 适用场景

- 在浏览器中直接分析论文、演示文稿与文档
- 通过联网搜索或学术模式获取带引用的最新信息
- 向 Gemini 提问并获得公式、图表与代码高亮的流式回答
- 导出聊天内容为 DOCX/PDF/PPTX/XLSX

## 场景标签

`聊天机器人` `文档解析` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L14: LittleAIBox combines browser-side document processing, AI request orchestration and streamed rich-content rendering
> L58: > **Private, Global AI Chat & Integration Platform**
> L153: - **Service-Backed Features**: Login, cloud sync, search and model replies require compatible services; a frontend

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `188ac033554c` · [字段定义](../../DATASET.md)*
