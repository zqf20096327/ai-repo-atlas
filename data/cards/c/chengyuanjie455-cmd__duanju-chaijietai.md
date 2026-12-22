# chengyuanjie455-cmd/duanju-chaijietai

⭐ 4 · JavaScript · NOASSERTION · 推送 2026-11-08 · [GitHub](https://github.com/chengyuanjie455-cmd/duanju-chaijietai) · 个人维护 · 中文 README

**短剧研究者的红果扫榜下载切镜听写逆推流水线与可视化工作台**

面向个人学习研究者的短剧结构拆解工具，分两半：pipeline/ 目录下的纯 Node 脚本流水线（扫红果榜单、下载剧集、ffmpeg 切镜、本地 MLX Whisper 听写、逐镜逆推、统计出报告），以及作为 DSH 桌面版侧边栏插件的 Web 工作台，把脚本变成可点按钮与可视化面板。两目录须一起安装；不装界面也可纯命令行运行。仅限个人学习，仓库不含影视素材，听写步骤目前仅在 Apple Silicon 上可跑。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫榜→下载→切镜→听写→逆推→速览 9 步一键拆解流水线
- 本地 MLX Whisper large-v3-turbo 听写生成字幕
- ffmpeg 场景切镜并逐镜抽帧生成 shots.csv 与关键帧
- DSH Web GUI 侧边栏插件 + 命令行两种用法

## 适用场景

- 批量扫红果榜单并逐集拆解短剧结构
- 本地生成字幕并逆推逐镜台词剧本
- 跨剧积累剧情模式库做经验打分预测

## 场景标签

`语音识别` `网页抓取` `图像视频处理` · 领域:效率与自动化

## 证据(README 行号)

> L24: |**流水线（引擎）**|`pipeline/`|纯 Node 脚本：扫榜、下载、ffmpeg 切镜、本地 Whisper 听写、逐镜逆推、统计、出报告|
> L124: |04 听写|`bin/asr.mjs`|`字幕/EPxxx.srt\|txt`、`全集字幕.md`|本地 MLX Whisper large-v3-turbo；`--prompt` 喂人名、压缩复读|

## 星数曲线

```mermaid
xychart-beta
    title "chengyuanjie455-cmd/duanju-chaijietai 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-15", "2026-12-22"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-02 3 → 2026-12-22 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `2872a86b7017` · [字段定义](../../DATASET.md)*
