# levox00/Kiku

⭐ 5 · JavaScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/levox00/Kiku) · [官网](https://github.com/levox00/Kiku/blob/main/control/docs/UI.md) · 个人维护

**Windows 自托管 Discord AI 语音伴侣：本地语音识别、对话与语音合成**

在 Windows PC 上本地运行语音识别、对话生成与语音合成的 Discord 语音伴侣，提供桌面 Studio 界面与 Discord 机器人两种使用方式，一对一通话无需 Discord 账号或 bot token。Cascade 流水线依次完成转写、回复、朗读，Brain 按说话人分分支存储记忆图谱，支持 Live2D 头像（Kiku Waifu）与多人群聊监听。默认本地模型（Nemotron ASR、Qwen3、VoxCPM2），可选 OpenRouter/Fish Audio/ElevenLabs 云端 API；要求 NVIDIA GPU、CUDA、Rust/MSVC 构建工具及约 9.9 GB 模型空间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地语音全流程：Nemotron ASR 转写、Qwen3 对话、VoxCPM2 语音合成
- 按说话人分分支的记忆图谱 Brain，支持逐人开关记忆存储
- 实验性本地语音 S2-Pro 与 Drama 3，后者支持第二 SSD 卸载与 FP8 读取
- 桌面端模型比较：1–3B 与 MoE 对话模型按四项技能评分排序

## 适用场景

- 在 Discord 语音频道里与本地模型驱动的虚拟角色对话
- 给 Live2D 桌面宠物接上语音与记忆能力
- 群聊中让机器人监听多位成员并按需应答
- 在本地比较和切换小参数对话模型与语音模型

## 场景标签

`语音 Agent` `语音合成` `语音识别` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L15: **Talk to Kiku through your microphone or in a Discord voice channel.** Kiku runs speech recognition, conversation 
> L92: **Cascade** transcribes speech, generates a reply and reads it aloud. **Duplex** handles audio directly, for exampl

## 星数曲线

```mermaid
xychart-beta
    title "levox00/Kiku 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-16 4 → 2026-12-19 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `3e8ef9e0d695` · [字段定义](../../DATASET.md)*
