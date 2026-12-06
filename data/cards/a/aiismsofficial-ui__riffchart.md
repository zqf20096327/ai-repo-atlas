# aiismsofficial-ui/riffchart

⭐ 3 · Python · GPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/aiismsofficial-ui/riffchart) · [官网](https://github.com/aiismsofficial-ui/riffchart/releases/latest) · 组织维护

**给节奏游戏玩家把任意歌曲自动生成 Clone Hero/YARG 谱面**

Windows 桌面应用：放入 mp3、YouTube 下载或音乐视频，一分钟左右生成可玩的 Clone Hero/YARG 自定义歌曲，包含 Easy 到 Expert 四档吉他与贝斯谱面、逐词时间轴歌词、独立音轨、highway 与背景。流程为分离吉他/贝斯等音轨、检测节拍生成 tempo map、用 transformer 模型写谱并做可玩性清理，内置编辑器供修正。全部在本地 PC 运行，歌曲不上传；歌词默认查 lrclib.net，也可用本地 Whisper 语音识别。自称独立项目，不下载音乐。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约一分钟生成四档难度吉他/贝斯谱面并含 star power、tempo、段落名与歌词
- 每轨乐器独立音频（guitar/bass/drums/vocals/keys），可在游戏中增减音量
- 内置谱面编辑器：Note Speed 同步播放、试弹打分、分区 AI 重谱、从 Expert 降档生成
- 支持 16 种动画背景与动画 highway 预设，可导出 .sng 或在 Moonscraper 中编辑

## 适用场景

- 把还没有人谱面的歌做成 Clone Hero/YARG 可玩曲目
- 生成初稿谱面后在编辑器里修正并分享 .sng
- 为歌曲批量生成 highway、背景并导出到游戏目录

## 场景标签

 · 领域:游戏工具/音乐

## 证据(README 行号)

> L23:  the music. RiffChart's AI listens to the song and does it in a minute or two: guitar, bass, star power,
> L36:  from the mix, finds the beats and builds a tempo map, writes the notes with a transformer model, then
> L152: **Start:** the RiffChart shortcut (or `RiffChart.bat` in its folder). It opens the app in your browser; close the 

## 星数曲线

```mermaid
xychart-beta
    title "aiismsofficial-ui/riffchart 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `794821100550` · [字段定义](../../DATASET.md)*
