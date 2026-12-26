# D3XSIM/pati-desktop-pet

⭐ 4 · GDScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/D3XSIM/pati-desktop-pet) · [官网](https://github.com/D3XSIM/pati-desktop-pet/releases/latest) · 个人维护

**像素风桌面宠物，可接本地 LLM 聊天并代你操作电脑**

用 Godot 4 制作的像素风桌面宠物应用，内置 Kuki（柴犬）与 Nane（幼龙）两个手绘角色，支持行走、跳跃、睡眠、饥饿等虚拟状态与物理拖拽交互。AI 为可选功能：通过设置界面连接 LM Studio、llama.cpp、KoboldCpp、Jan、Ollama 等本地服务或填入 OpenAI/Claude/Gemini 等 API key 后即可对话；不连接模型时使用预设句子。提供 agent 模式执行打开应用、整理桌面等多步请求，执行删除类操作前请求确认。不自行加载模型，空闲时 CPU 占用约 0.1%。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 可选：支持 LM Studio/llama.cpp/KoboldCpp/Jan/Ollama 本地接入及多家云 API key
- agent 模式执行打开应用、查找文件、写笔记等多步请求，删除前请求确认
- 屏幕状态感知（Windows，不截图不保存），如听音乐时跳舞、离开时睡觉
- 支持自定义角色：像素 sprite sheet + pet.json 或 3D voxel 模型

## 适用场景

- 想在桌面养一只会聊天的像素宠物
- 用本地模型离线对话，保护隐私
- 让宠物代为打开应用、查找文件、写便签

## 场景标签

`聊天机器人` `AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L1: # Pati 🐾
> L46: - **Yapay zekâ isteğe bağlı**: Model bağlamazsan Pati hazır cümleleriyle yine konuşur.
> L54: - **Bilgisayarda iş yapar (ajan)**: "Spotify'ı aç", "YouTube'da lofi aç", "İndirilenler'deki faturayı bul ve aç", "

## 星数曲线

```mermaid
xychart-beta
    title "D3XSIM/pati-desktop-pet 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-10 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `227cebc52a75` · [字段定义](../../DATASET.md)*
