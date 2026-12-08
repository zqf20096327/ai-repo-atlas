# RanaShiva/sthanik

⭐ 3 · Python · MIT · 推送 2026-11-02 · [GitHub](https://github.com/RanaShiva/sthanik) · 个人维护 · 中文 README

**本地运行的 LFM3 模型 AI 工作室：聊天/视觉/语音/文档全离线**

围绕 Liquid AI 的 LFM3 模型构建的本地 AI 应用：通过 llama.cpp 在用户自己的 GPU/CPU 上运行模型，用 stable-diffusion.cpp 生图，覆盖聊天、图像/视频理解、语音问答与转录、文档与图表生成（Word/PPT/Excel/PDF/SVG）。首次运行检测硬件并自动下载匹配的引擎与模型；除初始化下载与可选搜索外数据不出本机。提供 Windows/macOS/Linux 安装包，亦可从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 首次运行自动检测 OS/CPU/GPU/内存并下载匹配引擎与模型
- 聊天生成流程图、幻灯片等文件并做结果校验
- 语音问答、录音转录与文本朗读
- 长期记忆、skills、MCP 工具服务器、私有会话开关

## 适用场景

- 无网络环境下在本地电脑使用多模态 AI 助手
- 一句话生成流程图/幻灯片等可用文件
- 对照片和视频做本地识别与摘要
- 对隐私敏感的离线语音对话与录音转录

## 场景标签

`AI 助手` `多模态` `图像生成` `语音合成` · 领域:对话与助手

## 证据(README 行号)

> L5:  A local AI studio for Liquid AI's LFM3 models.
> L16: Sthanik (स्थानिक, "local") runs the models through llama.cpp on your own GPU or CPU, and draws pictures with stable
> L55: Download the file for your system from the **Releases** page:

## 星数曲线

```mermaid
xychart-beta
    title "RanaShiva/sthanik 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `65664f67ada5` · [字段定义](../../DATASET.md)*
