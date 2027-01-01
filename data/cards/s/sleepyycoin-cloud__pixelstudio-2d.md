# sleepyycoin-cloud/pixelstudio-2d

⭐ 3 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/sleepyycoin-cloud/pixelstudio-2d) · 个人维护

**本地德语短视频生成器：从想法产出可发布的 TikTok/Shorts 视频**

在 Windows PC 本地运行的短视频生成管线：输入主题或选择风格后，依次调用文本模型写脚本、TTS 生成德语配音、图像模型逐场景出图、生成说话角色动画、混音配乐，最终剪辑成竖屏视频并输出缩略图与发布文案。内置四种风格（解说、火柴人、水果剧、现实剧），各带写作规则与示例剧本。安装流程刻意留空，由 Claude 读取 CLAUDE.md 自动检查硬件、下载模型并搭建（ComfyUI 等），也可按 EINRICHten.md 手动完成；界面支持逐场景编辑与对话式修改。作者声明项目尚处早期，仅在无独显的云 Windows 机器上测试，其他显卡配置未验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 脚本、配音、图像、字幕、剪辑、发布文案一站式本地生成
- 由 Claude 读取 CLAUDE.md 自动完成环境检查与模型下载搭建
- 四类模型按需轮流加载以适配有限显存，说话片段与起始帧比对不合格则重生成
- 内置四种视频风格，各带写作规则与示例剧本

## 适用场景

- 批量制作德语 faceless 短视频发布到 TikTok/Shorts/Reels
- 在本地 PC 上不依赖云服务生成带配音与字幕的解说视频
- 通过 Claude 对话式扩展新风格或修改字幕、脚本逻辑

## 场景标签

`图像生成` `语音合成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Erstell KI-Videos auf Deutsch, lokal auf deinem eigenen PC. Aus einer Idee werden Skript, Stimme, Bilder, Untertit
> L116: **Die lokale KI richtet Claude für dich ein.** Claude übernimmt dabei:
> L189: Vier Arten von KI-Modellen arbeiten nacheinander: eins für Text, eins für Stimmen, eins für Bilder und eins für sp

## 星数曲线

```mermaid
xychart-beta
    title "sleepyycoin-cloud/pixelstudio-2d 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `058a5537eeab` · [字段定义](../../DATASET.md)*
