# FerventOrange/cutpoint

⭐ 16 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/FerventOrange/cutpoint) · [官网](https://pypi.org/project/cutpoint/) · 组织维护

**本地运行的 agent 驱动视频剪辑工具：找亮点、切片段、拼合集**

Cutpoint 在本地分析长录像（游戏、运动相机、体育、 talk、360 视频），检测片段类型与精彩时刻并评分，切出片段、生成带时间戳的转录、组装成 final.mp4 或 DaVinci Resolve 时间线，也支持 9:16 竖版输出。可通过编码 agent（Claude Code 等 CLI agent）、浏览器工作区或命令行三种方式驱动；视觉检测默认开启但可关闭。原文件不改写，托管模型可选且默认关闭。安装器自动配置 uv、Python 3.13 与 ffmpeg。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种驱动方式：CLI agent、本地浏览器工作区 `cutpoint ui`、单命令 `cutpoint edit`
- 自动检测素材类型并评分（`--style auto`），不确定片段交由视觉模型判定
- 输出 final.mp4、带时间戳转录、DaVinci Resolve 时间线与竖版短视频
- 全部分析在本地运行，可选 Ollama 做素材检查、帧评分与本地对话

## 适用场景

- 把游戏直播录像剪成 60 秒集锦
- 从运动相机/骑行录像生成竖版短视频
- 找到搞笑片段并先预览再组装
- 导出时间线到 DaVinci Resolve 精剪

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: Cutpoint finds the best moments in long recordings (gameplay, action-cam, sport, talk or 360
> L6: video), cuts them into clips and assembles a finished video. Drive it from your coding agent,
> L67: - Optional: Ollama

## 星数曲线

```mermaid
xychart-beta
    title "FerventOrange/cutpoint 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 17
    line [10, 11, 12, 13, 14, 16, 16]
```

2026-12-03 10 → 2027-01-02 16（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c88bd6cd8bd0` · [字段定义](../../DATASET.md)*
