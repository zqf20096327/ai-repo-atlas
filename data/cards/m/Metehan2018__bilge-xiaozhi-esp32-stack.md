# Metehan2018/bilge-xiaozhi-esp32-stack

⭐ 7 · 推送 2026-12-18 · [GitHub](https://github.com/Metehan2018/bilge-xiaozhi-esp32-stack) · 个人维护 · 中文 README

**为 ESP32 语音机器人搭建本地三服务器栈的配置指南**

一套运行 ESP32 语音机器人的本地三服务器部署与配置指南：8080 端口用 llama-server 加载土耳其 TÜBİTAK 开发的 Bilge 9B 聊天模型（GGUF），8001 端口运行 Whisper 本地土耳其语语音识别，8000/8003 端口运行 xiaozhi-server 提供 WebSocket 应用与 MCP 路由。仓库以文档组织，涵盖模型启动脚本与参数、ASR 配置、提示词与停用序列、emoji 过滤、ESP32 固件硬件说明，并提供 Windows 批处理启动脚本。不含 API key 与模型权重，需自行准备本地文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地三服务器架构：llama-server (8080)、Whisper ASR (8001)、xiaozhi-server (8000/8003)
- 加载 TÜBİTAK 开发的土耳其语大模型 bilge-9b-sohbet-v1.gguf，全程本地运行无需云端
- 提供提示词/停用序列调优、emoji 过滤与可复现部署文档
- 附 3D 打印 ESP32-S3 底盘与 OLED 屏的硬件集成说明

## 适用场景

- 在本地服务器上搭建土耳其语语音对话机器人
- 将 ESP32-S3 硬件接入本地 LLM 与 ASR 服务
- 构建不依赖云端的隐私保护语音助手原型

## 场景标签

`语音 Agent` `语音识别` · 领域:对话与助手

## 证据(README 行号)

> L3: A local three-server setup and configuration guide for running an ESP32-based robot powered by **Bilge LLM** (`bilge
> L10: - **LLM (8080):** `llama-server.exe` (`llama-b13269-bin-win-cuda-12.4-x64`) + `bilge-9b-sohbet-v1.gguf`
> L12: - **App / WebSocket (8000 / 8003):** `xiaozhi-server/app.py`

## 星数曲线

```mermaid
xychart-beta
    title "Metehan2018/bilge-xiaozhi-esp32-stack 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 4 --> 8
    line [5, 6, 7, 7]
```

2026-12-21 5 → 2026-12-31 7（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `84ed48aecfa9` · [字段定义](../../DATASET.md)*
