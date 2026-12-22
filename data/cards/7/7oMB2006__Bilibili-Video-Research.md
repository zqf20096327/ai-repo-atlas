# 7oMB2006/Bilibili-Video-Research

⭐ 20 · JavaScript · MIT · 推送 2026-11-22 · [GitHub](https://github.com/7oMB2006/Bilibili-Video-Research) · 个人维护 · 中文 README

**为 MCP 客户端把 B 站视频链接转成带证据溯源的研究报告**

一个本地 MCP 服务器，接入 Codex、OpenCode 等 MCP 兼容客户端。输入 Bilibili URL 与研究问题，按 language（字幕或 ASR 转录）、vision（仅画面）、multimodal（音画）三种模式提取证据，输出研究报告：开头为 provenance 与确定性的 VIDEO CONTEXT 元数据块，区分公开元数据、字幕/ASR、视频帧与被标记为不可信的评论区内容，附时间戳与来源限制说明。运行需 Node.js 24+ 与一个模型提供商 API key（默认 StepFun，可选 Gemini），每类客户端需单独注册并自行编写包装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种证据模式（language/vision/multimodal），按问题所需证据选择
- 输出含 provenance 与确定性 VIDEO CONTEXT 块，区分元数据/ASR/画面/评论区来源
- 评论区内容默认采样并标记为不可信社区上下文
- 提供 Codex、OpenCode、DSH、Step Code 四类客户端的注册配置

## 适用场景

- 让 agent 客户端根据 B 站视频内容回答带出处的具体问题
- 长视频中指定时间段做画面或讲解的证据核查
- 将视频中的口述、界面、弹幕/评论信息按可信度分级引用

## 场景标签

`语音识别` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L9:  An evidence-aware Bilibili video research MCP for Codex, OpenCode, and other MCP-compatible clients.
> L34: |`language`|Bilibili captions when available; otherwise the selected provider's transcription/ASR path (`stepaudio-
> L35: |`vision`|StepFun `step-3.7-flash` by default|Audio and background music|Interfaces, workflows, experiments, object

## 星数曲线

```mermaid
xychart-beta
    title "7oMB2006/Bilibili-Video-Research 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-02", "2026-12-22"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-23 19 → 2026-12-22 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e7193324e1c8` · [字段定义](../../DATASET.md)*
