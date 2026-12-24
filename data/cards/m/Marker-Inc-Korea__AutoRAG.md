# Marker-Inc-Korea/AutoRAG

⭐ 6,116 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Marker-Inc-Korea/AutoRAG) · [官网](https://dazziapp.com) · 组织维护 · 中文 README

**本地索引文件/邮件/聊天，供 AI agent 检索引用**

提供 MCP 服务器、CLI 与 TypeScript SDK 的本地检索引擎：将 PDF/Office/音视频/Gmail/Slack/Discord/编码会话等来源预解析为本地镜像，增量索引后以 SPLADE 稀疏检索、本地向量、重排序与镜像 grep 组合返回带引用的答案。无需 Docker 与云端上传，可经一条提示词接入 Claude Code、Cursor、Gemini CLI 等 MCP 客户端，也可独立运行；另提供 Dazzi 桌面应用与 legacy Python AutoRAG（RAG AutoML）。要求 Node>=24 或 Bun>=1.2、8GB 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条提示词安装并注册 AutoRAG Lite MCP 服务器，接入任意 MCP 客户端
- 覆盖文档、电子表格、音视频、邮件、云盘、聊天与编码会话等来源（见 L41-47 格式表）
- SPLADE+本地 EmbeddingGemma 2 向量+重排序+镜像 grep 的混合检索
- macOS/Linux/Windows 三平台 OS 级只读沙箱运行，默认禁写

## 适用场景

- 让编码 agent 直接检索本地 PDF/Office/邮件/聊天内容
- 跨本地幻灯片、Gmail 与 Slack 联合检索并给出引用出处
- 在音视频中按时间戳定位讨论片段
- 为个人或企业语料构建离线本地 RAG 检索

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L9:  Works standalone or connects to almost any AI agent — Claude Code, Claude Duet, OpenCode, Codex, Cursor, Gemini CLI
> L136: |**MCP Server**|Give Claude Code, Claude Duet, OpenCode, Codex, Cursor, Gemini CLI &amp; Hermes eyes on your files
> L53: Works on **macOS, Linux, and Windows** (`>= 8 GB RAM`, Node `>= 24` or Bun `>= 1.2`). **No Docker. No cloud upload.

## 星数曲线

```mermaid
xychart-beta
    title "Marker-Inc-Korea/AutoRAG 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 5936 --> 7118
    line [6258, 6169, 6224, 6253, 6118, 6153, 6189, 6364, 6441, 6488, 6535, 6664, 6816, 7006, 7010, 6680, 6796, 6963, 7016, 7020, 6335, 6367, 6401, 6413, 6034, 6103, 6116]
```

2026-11-25 6,258 → 2026-12-24 6,116（-142）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `5abbb0c196d5` · [字段定义](../../DATASET.md)*
