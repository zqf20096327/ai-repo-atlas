# calderbuild/agentcut

⭐ 72 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/calderbuild/agentcut) · [官网](https://calderbuild.github.io/projects/) · 个人维护 · 中文 README

**多智能体文本生成视频流水线：一条提示产出带配音字幕的 MP4**

基于 FastAPI + SSE 的本地视频生成服务：六个专职 agent（导演、编剧、视觉、配音、音乐、剪辑）按固定制作流水线协作，从一段文本提示生成含旁白、字幕和背景音乐的完整 MP4。视觉、配音、音乐三个 agent 在脚本就绪后并行执行，最终由 ffmpeg 拼接合成。依赖用户自备 MiniMax API key，无托管 demo；每次运行消耗 MiniMax 积分，视频片段为主要成本来源，3 镜头视频约 10 元人民币量级。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个专职 agent 组成的多智能体制作流水线（Multi-agent SOP）
- 视觉、配音、音乐生成并行执行以缩短总时长
- SSE 流式实时展示各 agent 状态与耗时计时器
- 5 种一键风格预设（科技产品/旅行 Vlog/社媒广告/讲解/品牌故事）

## 适用场景

- 输入文字描述自动生成带旁白字幕的短视频
- 制作社媒广告或品牌故事类宣传视频
- 本地部署用自己的 API key 批量产出视频

## 场景标签

`多智能体` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L8: Turn a text prompt into a finished video. Six AI agents (director, scriptwriter, visual, voice, music, editor) work 
> L54: |Backend|Python FastAPI + SSE streaming|

## 星数曲线

```mermaid
xychart-beta
    title "calderbuild/agentcut 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-19", "2026-12-23"]
    y-axis "stars" 70 --> 73
    line [71, 72, 72]
```

2026-12-16 71 → 2026-12-23 72（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `a3602cd57e40` · [字段定义](../../DATASET.md)*
