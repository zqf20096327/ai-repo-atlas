# eternalyouthy/serum-finder

⭐ 17 · Python · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/eternalyouthy/serum-finder) · [官网](https://t.me/serumfinder) · 个人维护

**音频样本找 Xfer Serum 相似预置的离线 VST3 插件**

以 VST3 乐器、独立桌面应用和安装器三种形式分发：把本地 Serum 1/2 预置库中的每个预置经用户自己的 Serum 渲染为 CQT 频谱指纹与 2.5M 参数 ONNX 音色编码器嵌入（训练于 186,537 个渲染视图），并计算 CLAP 嵌入；拖入音频样本后在本地 Python FastAPI 服务中做混合评分检索，返回 Top-K 匹配预置，支持试听、拖入 Serum、从混音录制检索。索引渲染约 1 小时/2000 预置；README 注明精度数据基于作者自有库，出域风格精度会下降。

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

- 本地索引：预置经用户自身 Serum 渲染为 CQT 指纹与 2.5M 参数 ONNX 音色嵌入
- 三种得分混合检索（ONNX 音色编码器、CQT 指纹、CLAP），带 CSLS 归一化
- Serum Finder Capture 效果器可从项目混音录制音频片段检索（最长 60 s）
- 提供 Windows 安装器与 macOS Universal（arm64+x86_64）安装包

## 适用场景

- 拿到一段音频采样，想找本地库里音色相近的 Serum 预置
- 在不打开 DAW 的情况下用桌面应用检索预置
- 从正在制作的项目里录制一段旋律/和弦来查找匹配音色

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L5: Drop an audio sample, get the **Xfer Serum** presets that sound like it. Works offline with your own
> L20:  fingerprint and a 256-dim embedding from a custom **2.5M-parameter** (`2,488,557` params) 2D ResNet ONNX
> L24: 2. **Search.** Dropped samples are analyzed across onset-gated 1 s windows with CSLS hubness normalization

## 星数曲线

```mermaid
xychart-beta
    title "eternalyouthy/serum-finder 星数(近 8 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 18
    line [11, 12, 13, 14, 15, 16, 17, 17]
```

2026-12-10 11 → 2027-01-02 17（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `d7980a9c2de6` · [字段定义](../../DATASET.md)*
