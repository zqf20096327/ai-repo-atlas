# Blizaine/Maestro

⭐ 1,155 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/Blizaine/Maestro) · [官网](https://pinokio.computer) · 个人维护

**面向创作者的全本地 AI 视频/图像/音乐工作室**

集生成与剪辑于一体的本地创意工作室：Studio 模块从文本或参考生成视频、图像与音频（含音乐、语音、克隆声音、音效）；Director 模块用 LLM 从一首歌或故事规划分镜、准备角色参考与关键帧并生成片段；Editor 提供非破坏性多轨时间线剪辑并可把片段回送 AI 再生成。基于 WanGP 流水线，通过 Pinokio 一键安装；本地运行需 Windows/Linux 加 NVIDIA GPU，Mac 可远程浏览器访问。外部 AI 服务与远程访问均为可选。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Director 从单个提示规划完整音乐视频/短片（Auto/Manual 两模式）
- 支持 MiniMax H3、LTX、Flux、Qwen 等本地模型与 CivitAI LoRA 管理
- 内置 MCP 服务，兼容 agent 可提交 Studio/Director 任务并管理项目
- Auto-Tune 按 GPU/VRAM/RAM 自动选择初始设置

## 适用场景

- 在本机一键生成音乐视频或短片并完成剪辑
- 用可复用角色参考保持多镜头人物一致性
- 通过 MCP 让自己的 AI agent 驱动视频生产流程

## 场景标签

`视频生成` `图像生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: A one-click local AI **creative studio, director, and video editor** for creators. Maestro combines a modern interfa
> L13: Create with **Studio**, plan a production with **Director**, and finish it in the **Editor**. Local models run on y
> L17: - **Director — music videos and short films.** Turn a song or story into a shot plan, prepare character references 

## 星数曲线

```mermaid
xychart-beta
    title "Blizaine/Maestro 星数(近 26 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1001 --> 1169
    line [1015, 1020, 1026, 1034, 1038, 1046, 1055, 1059, 1068, 1080, 1091, 1096, 1113, 1117, 1122, 1124, 1126, 1130, 1136, 1139, 1146, 1147, 1149, 1152, 1153, 1155]
```

2026-11-26 1,015 → 2026-12-25 1,155（+140）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e34628ae5787` · [字段定义](../../DATASET.md)*
