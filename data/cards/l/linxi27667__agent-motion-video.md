# linxi27667/agent-motion-video

⭐ 3 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/linxi27667/agent-motion-video) · [官网](https://linxi27667.github.io/agent-motion-video/) · 个人维护 · 中文 README

**AI 编写的旁白与镜头脚本编译成 MP4 的视频引擎**

以 Python CLI（amv）组织的确定性动效视频引擎：时间轴、配音与混音由 Python 处理，画面通过 Headless Chromium/Edge 按帧渲染 HTML/Canvas（含 WebGL2），FFmpeg 合成 H.264/AAC。提供讲解、动画、电影三种模式及教程模式，支持 `--aspect 9:16`/`16:9`、草稿/精修画质档、并行渲染、styleframes 预审与 audit 检查。旁白默认使用 Edge TTS 在线合成并缓存，可切 `--tts-mode silent` 离线排片或使用自带录音。依赖 uv 管理环境，浏览器可用 `playwright install chromium` 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按帧调用 HTML/Canvas/WebGL2 渲染，输出确定性可并行导出
- Edge TTS 广播级配音节奏控制，支持缓存与离线 silent 模式
- BGM 节拍网格、合成与自动闪避混音命令（beat-grid/synth-bgm/mix-bgm）
- styleframes→audit→render 的创作流程与关键帧拼图检查

## 适用场景

- 给 AI 一句话生成分镜与画面，产出可剪辑的视频工程
- 把一张原理图或截图做成带旁白字幕的教程视频
- 无网环境下用 silent 模式离线排片并替换已有录音

## 场景标签

`视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: 把逐句旁白和自己写的镜头编译成 MP4。Python 负责时间轴、配音与合成，Chromium 或 Edge 按帧调用 HTML/Canvas，FFmpeg 输出 H.264 / AAC。Agent 负责理解主题、写剧本、选择媒介和
> L102: `author` 创建原创工作室（自带双层 `WebGL2 + 2D Canvas` 舞台与零依赖美术引擎 `amv_craft.js`）。可用 `--aspect 16:9` 输出 1920×1080 横屏，或用 `--asp
> L146: |命令|用途|

## 星数曲线

```mermaid
xychart-beta
    title "linxi27667/agent-motion-video 星数(近 2 点)"
    x-axis ["2026-12-25", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d1b0724d1a09` · [字段定义](../../DATASET.md)*
