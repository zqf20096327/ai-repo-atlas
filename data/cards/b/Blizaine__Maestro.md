# Blizaine/Maestro

⭐ 1,130 · Python · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/Blizaine/Maestro) · [官网](https://pinokio.computer) · 个人维护

**面向创作者的本地 AI 视频/图像/音乐生成工作室**

在本地 PC 上运行的 AI 创意工作室，包含三个部分：Studio 用于文生视频、图像与音频（音乐、语音、克隆声音、音效），Director 从歌曲或故事生成镜头计划并完成短片/音乐视频制作（Auto/Manual 两种模式），Editor 提供非破坏性多轨时间线剪辑并可回送 AI 生成。内置 LLM 辅助提示词与制作规划，本地模型首次使用时下载；外部服务与远程访问可选。基于 WanGP 管线，通过 Pinokio 安装，更新由启动器完成。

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

- Director 模式从单个提示词生成镜头计划、角色参考与关键帧并合成成片
- Studio 支持 MiniMax H3、LTX、Flux、Qwen、MOSS、Fish Audio 等本地模型
- Auto-Tune 根据 GPU/VRAM/RAM 自动选择起始设置，支持量化与内存卸载
- 内置 MCP 服务，供外部 AI agent 提交任务与管理项目；可选接入 ComfyUI 服务器

## 适用场景

- 在本地 PC 上从文本生成视频、图像和音乐
- 把一首歌或故事自动规划成音乐视频或短片
- 在时间线编辑器中剪辑 AI 生成的素材并导出
- 让外部 AI agent 通过 MCP 调用生成与项目管理功能

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: A one-click local AI **creative studio, director, and video editor** for creators. Maestro combines a modern interfa
> L11: Create with **Studio**, plan a production with **Director**, and finish it in the **Editor**. Local models run on y
> L16: - **Studio — video, images and audio.** Generate from text or references; animate, extend, blend and edit video; cr

## 星数曲线

```mermaid
xychart-beta
    title "Blizaine/Maestro 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 952 --> 1146
    line [968, 974, 976, 986, 989, 990, 999, 1006, 1015, 1020, 1026, 1034, 1038, 1046, 1055, 1059, 1068, 1080, 1091, 1096, 1113, 1117, 1122, 1124, 1126, 1130]
```

2026-11-17 968 → 2026-12-16 1,130（+162）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `6834005682f9` · [字段定义](../../DATASET.md)*
