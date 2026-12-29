# luqni/akal-starter

⭐ 13 · C · MIT · 推送 2026-12-27 · [GitHub](https://github.com/luqni/akal-starter) · [官网](https://huggingface.co/akal-lm) · 个人维护

**在笔记本/手机上 100% 离线运行 Akal 印尼语小模型的入门包**

提供安装脚本与指南，帮助用户在无 GPU 的笔记本、PC、手机上通过 Ollama 或 GUI 应用（PocketPal、LM Studio、Jan.ai）运行 Akal 系列印尼语模型（1B、Nano-270M、Embed、Islamic-1B）。脚本自动检查 Ollama、下载所选模型并配置对话模板；另附 web-rag 脚本，读取本地 .txt/.md/.pdf 做离线检索问答，支持 Web UI 与 CLI 两种模式。仓库脚本为 MIT 许可，模型权重遵循 Google Gemma 条款；README 明确说明 1B 模型在复杂数学、编码、无参考事实问答上可能出错。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一行脚本通过 Ollama 安装并运行 Akal 模型（install.sh / install.ps1）
- 本地 Web RAG：读取 .txt/.md/.pdf，支持 Web UI 与 CLI 模式
- 提供 4 个模型的文件体积与空闲 RAM 需求对照表（最低 RAM<1GB 可运行）
- 模型以 GGUF 格式发布在 Hugging Face（akal-lm 组织）

## 适用场景

- 在低配置旧笔记本或手机上离线跑印尼语聊天模型
- 本地文档离线问答，数据不出设备
- 按伊斯兰教义问答场景使用 Akal-Islamic-1B 助手

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L25: ### Cara 2: 1-Baris Perintah via Ollama (Cepat & Otomatis)
> L44: ### Cara 3: Web UI Lokal + Tanya-Jawab Dokumen (RAG Offline)
> L42: Installer akan otomatis mengecek Ollama, mengunduh model Akal pilihan Anda, memasang template percakapan yang tepat

## 星数曲线

```mermaid
xychart-beta
    title "luqni/akal-starter 星数(近 4 点)"
    x-axis ["2026-12-25", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 3 --> 14
    line [4, 5, 13, 13]
```

2026-12-25 4 → 2026-12-29 13（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `dfa5c065e3a5` · [字段定义](../../DATASET.md)*
