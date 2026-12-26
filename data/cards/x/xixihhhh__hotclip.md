# xixihhhh/hotclip

⭐ 625 · TypeScript · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/xixihhhh/hotclip) · [官网](https://xixihhhh.github.io/hotclip/) · 个人维护 · 中文 README

**本地运行的 AI 视频切片工具：长视频一键切成竖屏短视频**

面向创作者的桌面端开源切片工具，将长视频、直播回放、播客导入后由 AI 提名高光片段：本地词级转写（SenseVoice/Paraformer/FireRedASR2 等三档 CPU 友好引擎，可选 Qwen3-ASR 或 BYOK 云端）叠加 10 信号多模态证据（弹幕、直播聊天、YouTube 热度等），输出带传播分、开头钩子与理由的候选剪辑。支持横转竖重构、12 种动态字幕模板、剪映草稿/FCPXML/EDL 导出、草稿优先发布桥。全部处理在本地完成，不上传素材，AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 信号高光检测：ASR + 弹幕导入 + 直播聊天 + YouTube 热度
- 本地词级转写三档 CPU 引擎，支持导入已有 SRT/WebVTT
- 导出 9:16 竖屏、12 种动态字幕模板及剪映/FCPXML/EDL 草稿
- 12 工具本地 MCP 服务器，可从 Claude Code/Cursor 等 agent 调用

## 适用场景

- 把直播回放和播客批量切成短视频发布
- 本地处理未发布的素材，不希望上传云端
- 把切片交给剪映/FCP 做进一步精剪
- 让 AI agent 通过 MCP 自动化切片流水线

## 场景标签

`语音识别` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L90: 2. **Pick highlights**: Local word-level transcription (or import existing SRT/WebVTT) + 10-signal multimodal evide
> L100:  Pick a transcription engine ② Pick an ASR engine — three local CPU-friendly tiers (SenseVoice / Paraformer / Fire
> L134: Use HotClip's **12-tool local MCP server** directly from Claude Code, Claude Desktop, Cursor, or any MCP-compatibl

## 星数曲线

```mermaid
xychart-beta
    title "xixihhhh/hotclip 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 515 --> 629
    line [524, 526, 527, 531, 532, 542, 543, 546, 549, 554, 560, 567, 573, 574, 577, 579, 582, 585, 586, 595, 596, 598, 602, 607, 612, 615, 620]
```

2026-11-27 524 → 2026-12-26 620（+96）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4e1b93e98175` · [字段定义](../../DATASET.md)*
