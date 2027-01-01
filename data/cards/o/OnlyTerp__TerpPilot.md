# OnlyTerp/TerpPilot

⭐ 695 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/OnlyTerp/TerpPilot) · [官网](https://onlyterp.github.io/TerpPilot/) · 个人维护

**Windows 开源语音助手：语音操控电脑应用并转交任务给 AI agent**

面向 Windows 的开源语音助手：语音下达指令后，回答问题、操作已打开应用中的真实按钮、在屏幕上绘图标注，并把任务转交给其他 AI agent，在后台运行不占用鼠标。运行模型可选 Claude/ChatGPT 订阅、API key 或本地模型服务器（Ollama/LM Studio/llama.cpp/vLLM）。发送、删除等操作前需用户确认。提供 Windows 一行脚本安装、ZIP 手动安装，Mac 与 Linux preview 另行分发。README 自述项目尚处早期。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 语音操作真实 Windows 应用，发送/删除等操作先询问确认
- 本地模型后端支持 Ollama、LM Studio、llama.cpp、vLLM
- 短命令（翻页/调音量等）无需 AI 模型即时执行
- 支持唤醒词免手启动与语音听写

## 适用场景

- 语音向 ERP/表单类桌面应用录入订单等操作
- 口述让 agent 并行处理比较类任务
- 无障碍/免手场景下用语音浏览和操作电脑

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L16: TerpPilot is an open source voice assistant for Windows that uses your PC with you. Say what you want: it answers, 
> L75: |**A model server**|**Your own model** in Ollama, LM Studio, llama.cpp or vLLM, and a voice on your PC. Choosing a 

## 星数曲线

```mermaid
xychart-beta
    title "OnlyTerp/TerpPilot 星数(近 8 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 114 --> 747
    line [166, 299, 370, 545, 652, 684, 687, 695]
```

2026-12-24 166 → 2027-01-01 695（+529）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `540efb25e583` · [字段定义](../../DATASET.md)*
