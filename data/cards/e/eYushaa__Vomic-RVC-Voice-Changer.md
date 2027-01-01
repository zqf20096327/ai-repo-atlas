# eYushaa/Vomic-RVC-Voice-Changer

⭐ 7 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/eYushaa/Vomic-RVC-Voice-Changer) · [官网](https://vomic-rvc.github.io/) · 个人维护 · 中文 README

**Windows 实时 AI 变声器：加载 RVC 模型低延迟变声**

面向 Windows 10/11 的实时变声应用：加载任意 RVC v1/v2 模型，将麦克风输入转换为模型音色，README 称在 RTX 3060 上延迟约 40 ms。内置 35 种声音效果、神经网络降噪滤波、WAV 录制与本地 HTTP/WebSocket API，通过 VB-CABLE 虚拟麦克风接入 Discord、OBS 和游戏。全部处理在本地完成，无需账号与云端。安装方式为 Releases 中的安装包；AI 语音功能需额外下载约 3.3 GB 组件且依赖 NVIDIA 显卡。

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

- 加载任意 RVC v1/v2 模型实时变声，README 称 RTX 3060 上约 40 ms 延迟
- 35 种声音效果可叠加在 AI 变声结果上
- 神经网络降噪滤波（基于 DPDFNet）
- 本地 HTTP/WebSocket API 供机器人、游戏和流媒体设备调用

## 适用场景

- 在 Discord、游戏和直播中用变声后的声音说话
- 录制变声后或原始人声为 WAV 文件
- 通过 API 让机器人或 Stream Deck 远程切换音色

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L3:  Real-time AI voice changer (RVC) for Windows
> L11: **Speak live with any RVC voice: load a model, talk, and your voice comes out as the new one about 40 ms later (RTX
> L19:  🎭 AI voices Load any RVC v1 or v2 model and speak with it live. On an RTX 3060 the sound is only about 40 ms behin

## 星数曲线

```mermaid
xychart-beta
    title "eYushaa/Vomic-RVC-Voice-Changer 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 8
    line [3, 5, 7, 7]
```

2026-12-27 3 → 2027-01-01 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `678355dd761b` · [字段定义](../../DATASET.md)*
