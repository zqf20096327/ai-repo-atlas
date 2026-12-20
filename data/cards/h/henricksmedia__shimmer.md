# henricksmedia/shimmer

⭐ 35 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/henricksmedia/shimmer) · [官网](https://treqmusic.com/tools/shimmer) · 个人维护

**清理 Suno 等 AI 音乐生成伪影并母带化的本地工作室**

面向用 Suno、Udio 等 AI 音乐工具生成曲目的用户，Shimmer 提供三区信号顺序工作流：清理区用 AI Sweep 扫描并识别生成伪影（中频闪烁、高频光泽、相位失真等），塑形区提供 8 种母带风格、12 段 EQ 与参考轨匹配，导出区设置 LUFS 目标并生成发布文件。内置 4 门本地 AI 检测器，扫描完全离线，支持单轨/专辑/子文件夹批处理，提供四轨同步监听（原始/处理后/被移除内容/参考轨）用于验证。基于 Python 3.11+，浏览器界面运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI Sweep 自动扫描并分类 8 类生成伪影，触发 AI Fingerprint Shield
- 100% 本地运行的 4 门 AI 检测器，零上传、无速率限制
- 四轨同步监听：原始、处理后、被移除信号（可 +24 dB 监听）、响度匹配参考轨
- 8 种母带风格、双级真峰限制器与 Custom LUFS（−16 到 −6）

## 适用场景

- 清理 Suno/Udio 曲目中镲片上的嘶嘶声与人声塑料感
- 对 AI 生成曲目按目标 LUFS 做母带并导出发布文件
- 在频谱图上点击具体频率单独试听被移除的音调
- 批量检测与清理专辑或待发布子文件夹内的曲目

## 场景标签

 · 领域:音频处理/音乐制作工具

## 证据(README 行号)

> L7: *A free, offline mastering studio built for tracks made with Suno, Udio, and other AI music tools.*
> L66:  folder`, e.g. `distribute`) 100% locally with a 4-gate detector — zero

## 星数曲线

```mermaid
xychart-beta
    title "henricksmedia/shimmer 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20"]
    y-axis "stars" 23 --> 36
    line [24, 25, 26, 27, 28, 29, 32, 33, 34, 35, 35]
```

2026-11-21 24 → 2026-12-20 35（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `034a5a63a4ee` · [字段定义](../../DATASET.md)*
