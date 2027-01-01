# luqni/akal-starter

⭐ 20 · C · MIT · 推送 2026-12-31 · [GitHub](https://github.com/luqni/akal-starter) · [官网](https://huggingface.co/akal-lm) · 个人维护

**离线运行 Akal 印尼语轻量模型生态的入门安装包与指南**

面向个人与企业用户的引导包：提供 Git clone + 一行脚本安装 Ollama 并下载 Akal 系列模型（1B/Nano-270M/Embed/Islamic/MCU/Voice-ID），配套本地 Web RAG 应用读取 .txt/.md/.pdf、微控制器 C99 示例、24kHz CPU TTS 与 5 秒语音克隆、以及 WhatsApp 自动客服（GOWA+RAG）模板。全部声称 100% 离线、无 GPU 运行，模型权重托管于 Hugging Face，脚本 MIT、模型权重遵循 Gemma 条款。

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

- 5 种运行方式：PocketPal/LM Studio/Jan.ai 图形界面、Ollama 脚本、Web RAG、MCU、TTS
- Akal-MCU C99 移植可运行于 ESP8266/ESP32/RP2040/STM32（SRAM 低至 1.3 KB）
- 本地 Web RAG 支持文档问答与交互式 CLI 模式
- WhatsApp 客服模板含防误拒提示、查询同义扩展与后处理三项机制

## 适用场景

- 低配笔记本或手机上离线运行印尼语对话助手
- 本地文档问答（读取 txt/pdf，不经外网）
- 为小店搭建基于本地知识库的 WhatsApp 自动客服
- 在微控制器上部署离线印尼语推理

## 场景标签

`语音合成` `文档问答` `RAG` · 领域:内容生成

## 证据(README 行号)

> L27: ### Cara 2: 1-Baris Perintah via Ollama (Cepat & Otomatis)
> L44: Installer akan otomatis mengecek Ollama, mengunduh model Akal pilihan Anda, memasang template percakapan yang tepat
> L46: ### Cara 3: Web UI Lokal + Tanya-Jawab Dokumen (RAG Offline)

## 星数曲线

```mermaid
xychart-beta
    title "luqni/akal-starter 星数(近 6 点)"
    x-axis ["2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 21
    line [4, 5, 13, 19, 20, 20]
```

2026-12-25 4 → 2027-01-01 20（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `22454f44d5a1` · [字段定义](../../DATASET.md)*
