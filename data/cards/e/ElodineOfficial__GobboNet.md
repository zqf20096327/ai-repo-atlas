# ElodineOfficial/GobboNet

⭐ 208 · JavaScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/ElodineOfficial/GobboNet) · [官网](https://goblincorps.com/gobbonet) · 个人维护

**给非技术用户的本地 AI 聊天前端：一键安装、全程离线**

面向从未配置过本地模型的新手用户，提供一键安装器（.exe/.deb/.rpm/AppImage/.dmg）与命令行引导器，自动下载 llama.cpp 推理引擎与用户选定的模型，通过浏览器呈现聊天界面。内置硬件检测并按显存/内存推荐匹配模型（菜单含 18 个模型），附带约 146 MB 的检索模型用于角色从 lorebook/笔记中拉取相关内容。首次下载后完全离线运行，支持手机经局域网访问，需设置密码保护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键安装器与 launch.bat 引导：设密码、下载引擎、检测硬件、选模型
- 按 VRAM/RAM/磁盘自动推荐模型，预留至少 2 GB 余量
- 146 MB 检索模型按 CPU 运行，支持角色笔记/lorebook 检索注入对话
- 支持 Windows/Linux/macOS 三平台安装包，手机可经 LAN 访问

## 适用场景

- 零基础用户在自己电脑上跑本地聊天模型
- 不想数据出网的私密对话场景
- 在手机上通过家庭 Wi-Fi 使用 PC 上的模型

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L3: GobboNet lets you run an AI chatbot **on your own computer**, with no accounts, no monthly fees, and nothing sent to
> L96: Next it says the engine isn't installed yet and asks **"Download llama.cpp now?"** Type **Y** and press Enter. This
> L100: If you don't have a model yet, it checks your computer's hardware and shows a menu like this:

## 星数曲线

```mermaid
xychart-beta
    title "ElodineOfficial/GobboNet 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 190 --> 209
    line [191, 193, 194, 196, 197, 198, 199, 202, 204, 206, 208, 208]
```

2026-12-04 191 → 2027-01-02 208（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `fc036253df3d` · [字段定义](../../DATASET.md)*
