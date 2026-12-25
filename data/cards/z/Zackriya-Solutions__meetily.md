# Zackriya-Solutions/meetily

⭐ 33,697 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Zackriya-Solutions/meetily) · [官网](https://meetily.ai) · 组织维护

**本地运行的开源会议助手：录制、转写并生成会议纪要**

基于 Tauri 的桌面应用（Rust 后端 + Next.js 前端），在本地捕获会议音频、用 Whisper/Parakeet 模型实时转写，并以本地模型生成摘要；音频与转写结果不离开设备。提供 Windows (.exe)、macOS Apple Silicon (.dmg)、Linux (.deb/AppImage/脚本安装) 安装包及源码构建。摘要生成支持多个 AI 后端，默认推荐本地 Ollama。社区版 MIT 开源免费；PRO 版提供说话人识别、PDF/DOCX 导出、MCP/CLI/webhook 集成等付费功能。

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

- 本地 Whisper/Parakeet 转写，音频与转写不离开设备
- 实时会议转写与 AI 摘要生成
- 多平台安装包（Windows/macOS/Linux）及源码构建
- GPU 加速按平台自动启用（Metal/CoreML、Vulkan、OpenBLAS）

## 适用场景

- 本地离线记录会议并生成纪要
- 处理涉及隐私敏感讨论的会议记录
- 导入已有音频文件重新转写或换模型转写

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L24: A privacy-first AI meeting assistant that captures, transcribes, and summarizes meetings entirely on your infrastru
> L38: Meetily is a privacy-first AI meeting assistant that runs entirely on your local machine. It captures your meetings
> L118: Transcribe meetings entirely on your device using **Whisper** or **Parakeet** models. No cloud required.

## 星数曲线

```mermaid
xychart-beta
    title "Zackriya-Solutions/meetily 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 32982 --> 33762
    line [33047, 33084, 33097, 33115, 33136, 33166, 33215, 33253, 33288, 33299, 33319, 33343, 33402, 33424, 33448, 33466, 33487, 33508, 33525, 33549, 33567, 33582, 33594, 33621, 33636, 33658, 33697]
```

2026-11-26 33,047 → 2026-12-25 33,697（+650）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8d1a991f00af` · [字段定义](../../DATASET.md)*
