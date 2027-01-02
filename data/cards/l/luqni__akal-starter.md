# luqni/akal-starter

⭐ 39 · C · MIT · 推送 2027-01-01 · [GitHub](https://github.com/luqni/akal-starter) · [官网](https://huggingface.co/akal-lm) · 个人维护

**印尼语轻量 AI 本地运行启动包：安装脚本+离线 RAG+语音**

面向印尼语用户的 Akal 系列小模型（Akal-1B、Nano-270M、Embed、Islamic-1B、MCU、Voice-ID）的入门启动仓库：提供 install.sh/install.ps1 一键安装脚本（检测并调用 Ollama 下载模型）、本地 Web RAG 问答脚本（读取 .txt/.md/.pdf）、IoT 微控制器 C99 示例、CPU 离线 TTS 与 5 秒声音克隆的 Web Studio，以及 WhatsApp 客服机器人模板。README 同时列出各模型的文件体积与 RAM 需求表，并声明模型权重遵循 Gemma Terms of Use。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖笔记本/手机/微控制器（ESP8266/ESP32/RP2040/STM32）多档模型的 RAM 需求表
- 一键安装脚本自动检测 Ollama、下载 GGUF 模型并注册
- 本地 Web RAG：离线读取 .txt/.md/.pdf 文档问答
- CPU 离线印尼语 TTS 与 5 秒声音克隆（需 ffmpeg）

## 适用场景

- 在无 GPU 的笔记本或旧电脑上离线运行印尼语对话模型
- 对本地 PDF/TXT 文档做离线问答检索
- 在 ESP32 等微控制器上部署印尼语 AI
- 用 Akal-1B 搭建本地目录/FAQ 驱动的 WhatsApp 客服机器人

## 场景标签

`语音合成` `文档问答` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: Selamat datang di **Akal Starter**, panduan dan paket siap pakai untuk menjalankan ekosistem **Model Akal** (*AI rin
> L46: ### Cara 3: Web UI Lokal + Tanya-Jawab Dokumen (RAG Offline)
> L99: Web Studio (`http://localhost:8010`) juga punya panel **Ngobrol dengan Akal-1B**: pertanyaan dijawab model lokal la

## 星数曲线

```mermaid
xychart-beta
    title "luqni/akal-starter 星数(近 6 点)"
    x-axis ["2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 21
    line [4, 5, 13, 19, 20, 20]
```

2026-12-25 4 → 2027-01-02 20（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `54fdef0932db` · [字段定义](../../DATASET.md)*
