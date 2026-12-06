# ZenHG/ComfyUI-H3-Latent-Relay

⭐ 48 · Python · MIT · 推送 2026-10-26 · [GitHub](https://github.com/ZenHG/ComfyUI-H3-Latent-Relay) · [官网](https://registry.comfy.org/nodes/h3-latent-relay) · 个人维护 · 中文 README

**ComfyUI 节点包：用 latent 桥把 MiniMax-H3 多段视频拼成长片**

面向 ComfyUI 的 MiniMax-H3 视频续接节点包（11 个节点）：把上一段的 AV latent 尾段按真实位置写入本段 conditioning，不做二次 VAE 重编码、不在磁盘缓存解码帧，实现多段无缝续接与音画同裁；提供 Latent 存/读、拷贝桥、裁重叠、音频缝、Chain 连跑、Finite Run 无头展开、从已有视频起段、声锚锁定音色等功能。要求宿主 ComfyUI ≥0.35.0 且带 H3 支持，旧版上节点可注册但续接静默无效；权重不在包内，需按 ComfyUI 官方教程自行下载。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 上一段 AV latent 直接钉进下一段 conditioning，零重编码
- Chain 自动连跑推进段号，Finite Run 一次提交展开跑 N 段
- 声锚（voice_anchor）锁定跨说话人音色，四道兜底防出坏片
- 音画同裁一次裁两边，音频缝长度守恒

## 适用场景

- 用 MiniMax-H3 生成超过单段 15 秒的长视频
- 多段台词换人时锁定角色音色不漂移
- 从一段已有视频起段继续生成后续内容
- 无头/API 场景下一次提交跑完多段并自动拼片

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L1: # ComfyUI-H3-Latent-Relay
> L47: **它解决什么**：H3 分段生成时，"续接"要回答"新的一段怎么知道上一段结束在什么状态"。
> L69: |🔗 **H3 Relay · Copy Bridge（复合桥）**|上一段尾 AV latent **逐位拷贝**进本段初始 latent + 噪声掩码（钉住区不重绘）；接 `[16] conditioning` 时**并联**

## 星数曲线

```mermaid
xychart-beta
    title "ZenHG/ComfyUI-H3-Latent-Relay 星数(近 9 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-29", "2026-12-06"]
    y-axis "stars" 37 --> 49
    line [38, 40, 42, 44, 45, 46, 47, 48, 48]
```

2026-11-06 38 → 2026-12-06 48（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b99915a26b34` · [字段定义](../../DATASET.md)*
