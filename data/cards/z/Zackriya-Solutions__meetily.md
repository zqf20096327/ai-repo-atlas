# Zackriya-Solutions/meetily

⭐ 33,777 · Rust · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Zackriya-Solutions/meetily) · [官网](https://meetily.ai) · 组织维护

**本地运行的隐私优先会议助手：录制转写并生成会议纪要**

基于 Tauri（Rust 后端 + Next.js 前端）的桌面应用，在本地采集会议音频并实时转写，默认用本地模型生成摘要，音频与转写文本不离开设备。转写支持 Whisper 与 Parakeet 模型，可导入已有音频重新转写；摘要可接 Ollama、Claude、Groq、OpenRouter 或自定义 OpenAI 兼容端点。提供 Windows/macOS/Linux 安装包与 Linux 一行脚本安装。说话人识别、PDF/DOCX 导出、MCP/CLI 集成等属于付费 PRO 版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 32.6 天,年发版 6,18 位贡献者
- 涨星:近 1 天 **+48**(自 20261016 起算)
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / OLLAMA

## 能力要点

- 本地 Whisper/Parakeet 实时转写，音频不出本机
- 摘要后端可选 Ollama（本地）、Claude、Groq、OpenRouter 或自定义 OpenAI 兼容端点
- 麦克风与系统音频同时采集，含压限处理
- macOS 自动启用 Metal/CoreML，Windows 包含 Vulkan 构建的 Whisper

## 适用场景

- 在本地设备上为线上/线下会议生成实时转写与纪要
- 对数据不出企业环境有要求的团队记录会议
- 导入既有音频文件离线重新转写或换模型转写

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L38: Meetily is a privacy-first AI meeting assistant that runs entirely on your local machine. It captures your meetings
> L118: Transcribe meetings entirely on your device using **Whisper** or **Parakeet** models. No cloud required.

## 星数曲线

```mermaid
xychart-beta
    title "Zackriya-Solutions/meetily 星数(近 27 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 33072 --> 33841
    line [33136, 33166, 33215, 33253, 33288, 33299, 33319, 33343, 33402, 33424, 33448, 33466, 33487, 33508, 33525, 33549, 33567, 33582, 33594, 33621, 33636, 33658, 33697, 33723, 33751, 33777, 33777]
```

2026-11-30 33,136 → 2026-12-29 33,777（+641）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `af3522165eaf` · [字段定义](../../DATASET.md)*
