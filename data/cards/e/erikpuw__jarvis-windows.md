# erikpuw/jarvis-windows

⭐ 4 · Python · NOASSERTION · 推送 2026-11-04 · [GitHub](https://github.com/erikpuw/jarvis-windows) · 个人维护

**Windows 本地语音 AI 助手：越南语 STT/TTS 与多用户隔离**

面向 Windows 个人电脑的本地 AI 助理项目（v10.0.1），通过 llama.cpp 的 OpenAI 兼容 API 连接本地 LLM（Gemma4）与 EmbeddingGemma 2，功能覆盖语音对话、RAG 知识库（Obsidian Vault 同步、PDF/DOCX/TXT 索引）、健身与营养记录、超市比价与药品查询、新闻清洗、Windows 应用控制等。采用扁平工具路由（Jev 选工具 + Gemma 填参数）与多用户 RBAC 隔离，数据存储于 SQLite 和本地 Obsidian Vault。依赖 Python 3.11+、Node.js、Chrome 及预先启动的 llama.cpp 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地运行 LLM，经 llama.cpp 的 OpenAI 兼容 API 接入
- 多层语义检索 RAG（EmbeddingGemma 2 + FTS5），同步 Obsidian Vault
- 多用户 RBAC 与数据隔离，支持 Telegram Bot 多用户绑定
- 学习引擎按用户明确指令记录偏好，自演化 STYLE.md

## 适用场景

- 个人电脑上运行完全本地的越南语语音助手
- 为 Obsidian 笔记建立本地语义检索问答
- 多用户场景下隔离各自的对话与知识数据
- 查询越南本地超市价格与药店药品信息

## 场景标签

`AI 助手` `语音 Agent` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L19: **JARVIS** là dự án trợ lý AI độc lập, chạy cục bộ trên máy tính cá nhân (Windows), kết nối trực tiếp với mô hình n
> L21: Hệ thống được thiết kế theo kiến trúc **định tuyến công cụ phẳng (Flat Tool Routing)**, dùng LLM chính để quyết địn
> L92: - llama.cpp server tương thích OpenAI API: LLM mặc định ở cổng `8080`, embedding ở `8081`.

## 星数曲线

```mermaid
xychart-beta
    title "erikpuw/jarvis-windows 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-05"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-04 4 → 2026-12-05 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `2976df18f5cb` · [字段定义](../../DATASET.md)*
