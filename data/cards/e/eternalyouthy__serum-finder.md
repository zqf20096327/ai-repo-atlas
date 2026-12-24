# eternalyouthy/serum-finder

⭐ 15 · Python · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/eternalyouthy/serum-finder) · [官网](https://buymeacoffee.com/serumfinder) · 个人维护

**给音乐制作者：拖入音频样本，离线匹配本地 Serum 预设**

以 VST3/AU 乐器插件、独立桌面应用和安装器形式分发，为 Xfer Serum 1/2 预设库提供本地样本匹配。索引阶段用用户自己的 Serum 渲染各预设，生成 CQT 频谱指纹与 2.5M 参数 ONNX 音色编码器嵌入（训练自 186,537 个渲染视图），并以 CLAP 嵌入辅助；检索采用 CSLS 归一化的三路加权融合，可选 Deep Match 转录音符后重渲染。匹配在本地 FastAPI Python 服务中运行，支持 Top-7 预览并直接拖入 Serum。索引需通过本地 Serum 渲染，训练数据以作者自有预设库为主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 2.5M 参数 ONNX 音色编码器（186,537 个渲染视图训练）+ CQT 指纹 + CLAP 三路融合匹配
- 支持 Serum 1 (.fxp) 与 Serum 2 (.SerumPreset/.fxp)，重复预设自动折叠
- VST3/AU 插件、桌面应用与 Capture 录音效果器多种使用形态
- 纯 CPU 检索，热搜索约 0.52 s 中位数（约 15.3k 预设）

## 适用场景

- 拿到一段采样音色，找出本地库里相近的 Serum 预设
- 在 DAW 项目里录制轨道音频后直接搜索匹配预设
- 统一管理并去重本地 Serum 1/2 预设索引

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: Drop an audio sample, get the **Xfer Serum** presets that sound like it. Works offline with your own
> L19:  fingerprint and a 256-dim embedding from a custom **2.5M-parameter** (`2,488,557` params) 2D ResNet ONNX
> L26:  closest in pitch to the match. An opt-in **Deep Match** mode (`models/basic_pitch_nmp.onnx`) transcribes

## 星数曲线

```mermaid
xychart-beta
    title "eternalyouthy/serum-finder 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-24"]
    y-axis "stars" 10 --> 16
    line [11, 12, 13, 14, 15, 15]
```

2026-12-10 11 → 2026-12-24 15（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `c240146469b4` · [字段定义](../../DATASET.md)*
