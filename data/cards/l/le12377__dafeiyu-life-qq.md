# le12377/dafeiyu-life-qq

⭐ 8 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/le12377/dafeiyu-life-qq) · 个人维护 · 中文 README

**把 DeepSeek 接进 QQ 做陪伴 bot 的脱敏配置与安装教程档案**

一份仍在运行的 AstrBot 实例的完整配置档案：大脑接 DeepSeek API，经 NapCat 以 OneBot v11 协议接入 QQ；语音用本机 Breeze-TTS-2 声音克隆（GGUF/Vulkan），生图用本机 ComfyUI + MOSS-Image，记忆用 LivingMemory 加 Ollama bge-m3 向量与 FAISS，另经 MCP 接入 Obsidian 库写日记。仓库内容为脱敏后可照抄的配置、逐步安装记录与踩坑文档、十二天运行统计；聊天原文与数据库未公开，配套三个脱敏与统计脚本。面向想照着在 Windows 上复现的个人用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 脱敏配置与按十章编写的逐步安装/踩坑文档
- 本地声音克隆（Breeze-TTS-2，4.16 秒参考录音）与本地生图（ComfyUI）
- 记忆链路：bge-m3 向量 + FAISS + BM25/向量 RRF 融合检索
- 5 个自写补丁插件修流式 TTS、NapCat 50MB 上限等具体故障

## 适用场景

- 照文档在 Windows 电脑上从零搭一个接入 QQ 的陪伴 bot
- 复用其脱敏配置替换视频教程里按量计费的云端语音
- 参考其安装踩坑记录排查 AstrBot/NapCat/本地模型的部署问题

## 场景标签

`教程课程` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L23: 仓库里有三样东西：脱敏后可以照抄的配置、每一步的安装记录和踩坑、十二天的统计数字。聊天原文、记忆条目和数据库都没有公开。
> L27: |照视频从零装一遍|docs/setup.md，按视频的十章写|

## 星数曲线

```mermaid
xychart-beta
    title "le12377/dafeiyu-life-qq 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-23", "2026-12-25"]
    y-axis "stars" 5 --> 9
    line [6, 7, 8, 8]
```

2026-12-03 6 → 2026-12-25 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `80a69253e693` · [字段定义](../../DATASET.md)*
