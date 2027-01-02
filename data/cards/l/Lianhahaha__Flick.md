# Lianhahaha/Flick

⭐ 6 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Lianhahaha/Flick) · 个人维护

**AI 2D 动画 agent 原型：从参考视频生成语音、口型与 MP4 动画**

开源自研原型，输入参考视频与一句话简介，生成拍摄计划、角色、镜头与 MP4，角色路径包括代码绘制的 anime-cel 与 rig-c 骨骼绑定两种。语音由本地 Piper TTS 离线合成，Rhubarb 转换为 8 种口型；导演 agent 通过本地补丁接入 OpenCode 运行 DeepSeek 模型。面向想本地复现 2D 动画生成管线的开发者，当前为原型状态，仅 Windows 引导脚本，缺多角色对话与时间线编辑器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地离线 TTS（Piper）+ Rhubarb 口型同步管线
- 参考视频驱动运动、镜头、剪辑与节奏，画风来自锁定的美术预设
- OpenCode director 补丁支持 DeepSeek 等 OpenAI 兼容端点
- rig-c 骨骼角色（Spine 4.3）与 anime-cel 引擎合成

## 适用场景

- 从一段参考视频和简介生成带配音口型的 2D 短动画
- 本地离线生成角色语音与口型轨道
- 为 rig-c 骨骼角色构建透明帧序列与 walk cycle
- 用自有 OpenAI 兼容端点驱动 ReelMimic 导演 agent

## 场景标签

`语音合成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: **A working prototype of an AI 2D animation agent: script → voice → lip-sync → animated MP4.**
> L16: Flick is an open-source prototype of an AI 2D animation agent. It turns a
> L60: |OpenCode director (DeepSeek V4.1 Flash)|✅ Works via local patch|

## 星数曲线

```mermaid
xychart-beta
    title "Lianhahaha/Flick 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-14 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `88ca6496f4d1` · [字段定义](../../DATASET.md)*
