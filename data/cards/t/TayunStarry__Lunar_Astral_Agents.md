# TayunStarry/Lunar_Astral_Agents

⭐ 34 · C++ · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/TayunStarry/Lunar_Astral_Agents) · 个人维护 · 中文 README

**面向家用小显存 Windows 台式机的本地化桌面 AI 智能体**

纯本地运行的桌面人格模拟智能体平台，含月华（聊天/绘画/音乐/视频）与琉璃（文件/桌面操作）双人格，共享视觉理解、远期记忆与资源句柄，各自持独立 KV 快照上下文。推理、服务、调度、界面由 Go + CGO + C++ 实现，不用 Python、默认不联云，LLM/VLM/ASR/TTS/图像/音乐推理均在进程内原生后端完成。需 Windows 10/11 x64、NVIDIA 显卡与 VC++ 运行库，提供预编译 exe 与 PowerShell 源码构建两条路径；采用非商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双人格智能体，共享远期记忆与资源句柄机制
- 进程内原生推理运行时承载 LLM/VLM/ASR/嵌入/图像/音乐/多套 TTS
- 覆盖文本/图像/音频/音乐/视频/文件六类模态输入输出
- GPU 生成槽位按需换入换出，面向小显存优化

## 适用场景

- 在本地 Windows 台式机上运行全模态 AI 桌面人格助手
- 离线环境下的文生图、语音合成与音乐生成
- 让智能体本地读写整理文件、操作桌面

## 场景标签

`AI 助手` `图像生成` `语音合成` `多模态` · 领域:对话与助手

## 证据(README 行号)

> L5: > 面向**家用小显存 Windows 台式机**的全模态桌面人格模拟智能体。
> L33: - **Selenode Unified Inference Runtime**：一个进程内原生后端，同时承载 LLM / VLM / ASR / 嵌入 / 图像 / 音乐 / 三套 TTS / 歌词对齐 / 人声分离，通过 C 
> L10: - **月华**：聊天、绘画、写歌、演绎故事、看片、逛论坛、主动推送。

## 星数曲线

```mermaid
xychart-beta
    title "TayunStarry/Lunar_Astral_Agents 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-21 34 → 2026-12-20 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6dd93d2ddeae` · [字段定义](../../DATASET.md)*
