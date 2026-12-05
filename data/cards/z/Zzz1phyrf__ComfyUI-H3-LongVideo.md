# Zzz1phyrf/ComfyUI-H3-LongVideo

⭐ 208 · Python · 推送 2026-12-02 · [GitHub](https://github.com/Zzz1phyrf/ComfyUI-H3-LongVideo) · 个人维护 · 中文 README

**ComfyUI 长视频分段生成插件：MV 与数字人口播**

面向 ComfyUI 的 MiniMax H3 长音频分段生成插件，含 MV Generator 与 Talking Avatar 两个控制节点，覆盖分段审核、生成、单段重做、预览与合并；支持本地或 RunningHub 执行，附带 MV 与口播两份示例工作流。Key 保存在本地用户目录，输出按项目缓存并汇总脱敏错误日志。使用前需自备模型/LoRA/VAE 权重、ffmpeg 及扩写 API；RH 模式不在本地加载生成权重。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MV 与口播两类长视频分段生成与合并流程
- 本地 / RunningHub 双模式，支持分段审核与单段重做
- 种子随任务保存，失败重试与暂停恢复沿用种子
- 错误日志汇总与脱敏，密钥不写入工作流

## 适用场景

- 将长音频分段生成完整歌曲 MV 视频
- 用一张参考图生成数字人口播长视频
- 在本地与 RunningHub 云端之间切换执行生成

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: MiniMax H3 长音频分段生成插件，包含两个独立控制节点：**MiniMax H3 · MV Generator** 和 **MiniMax H3 · Talking Avatar**。两者均支持本地 / RunningHub
> L22: 示例模型名是参考，必须选择自己环境已有的权重。MV 使用 SelfLift-Avatar、ComfyUI-KJNodes 和 ComfyUI-YCNodes-MiniMax-H3 等画布节点；口播使用 ComfyUI 原生 H3、

## 星数曲线

```mermaid
xychart-beta
    title "Zzz1phyrf/ComfyUI-H3-LongVideo 星数(近 18 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-05"]
    y-axis "stars" 164 --> 212
    line [172, 168, 182, 187, 188, 190, 192, 194, 195, 199, 200, 201, 203, 204, 205, 207, 208, 208]
```

2026-11-02 172 → 2026-12-05 208（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c50f9c29c5e1` · [字段定义](../../DATASET.md)*
