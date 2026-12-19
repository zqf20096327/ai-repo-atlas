# henricksmedia/shimmer

⭐ 35 · Python · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/henricksmedia/shimmer) · [官网](https://treqmusic.com/tools/shimmer) · 个人维护

**为 Suno/Udio 生成的曲目去除 AI 痕迹并做母带的本地工具**

面向 AI 生成音乐的后期处理套件，在浏览器界面中分两步工作：先按问题卡片（固定啸叫、刺耳齿音、vocoder 梳状谱峰等）逐项清理 5–12 kHz 的生成伪影，再做响度目标、音色塑形与真峰限制的母带处理。内置 4 门限神经声码器检测器，扫描单曲/专辑后按三种保存模式选择性清理；提供 Original/Processed/Removed 三轨 A/B 监听与响度匹配对比。完全离线运行，首次启动经 uv 构建私有 Python 环境（约 5–10 分钟），设置存于用户目录。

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

- 4 门限神经声码器检测器 100% 本地扫描，零上传零限额
- Original/Processed/Removed 三轨即时 A/B 监听与响度匹配对比
- Recipe Seed JSON 完整存档，可 Save/Load 复现整套处理链
- 8 种母带风格、12 段参数 EQ 与 true-peak limiting

## 适用场景

- 清理 Suno/Udio 曲目里的高频嘶声与金属感伪影
- 把 AI 生成的歌按响度目标做母带后上传发行
- 批量扫描旧专辑并选择性重清理已母带的曲目
- 听 Removed 轨确认工具没削掉人声或旋律

## 场景标签

 · 领域:音乐制作/音频处理

## 证据(README 行号)

> L5: **Clean up AI music artifacts. Then master for release.**
> L52: - **Local AI Detector tab & pre-master vocoder comb cleaner.** A dedicated
> L55:  100% locally using a 4-gate neural-vocoder detector — zero uploads, zero rate

## 星数曲线

```mermaid
xychart-beta
    title "henricksmedia/shimmer 星数(近 12 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-11-29", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 22 --> 36
    line [23, 24, 25, 26, 27, 28, 29, 32, 33, 34, 35, 35]
```

2026-11-20 23 → 2026-12-19 35（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `56c53d202a95` · [字段定义](../../DATASET.md)*
