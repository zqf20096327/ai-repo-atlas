# yanfei0725/dsh-qwen-paint

⭐ 52 · JavaScript · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/yanfei0725/dsh-qwen-paint) · [官网](https://yanfei0725.github.io/dsh-qwen-paint/) · 个人维护 · 中文 README

**DSH 插件：本机 ComfyUI 生成图片/视频/语音**

DeepSeek Harness（DSH）的插件，经本机 ComfyUI 调用 Qwen-Image、Wan 2.2/XT-5B 与 Qwen3-TTS 权重，在对话中提供 draw_image、generate_video、generate_speech、inpaint_image、outpaint_image 等工具，产出图、视频、配音与大纲级 PPTX。数据仅走 127.0.0.1 回环、无需 API 密钥；支持 NVIDIA/Intel Arc/AMD/核显与 CPU 指令集分档加速。音频权重不自动下载；0.33.0 起许可为 BSL 1.1，0.32.1 及更早为 MIT。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文生图/局部重绘/四向扩图/高清放大/文生视频等十余个对话工具
- 数据仅走本机回环，代码层 net-guard 强制，无需 API 密钥
- 按 AVX2/AVX512/AVX512-BF16 指令集给五档 CPU 加速，含 8 GB 低内存档
- 生成历史存 SQLite，支持关键词/类型/日期检索与软删除

## 适用场景

- 在 DSH 对话里直接说需求出图或改图
- 本机离线生成带旁白的短视频与配音
- 同一角色跨多张图保持形象一致

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L1: # dsh-qwen-paint · (绘图)千问（优化版）
> L3: DSH 插件 / DeepSeek Harness：视频 / 生图 / TTS / PPT 全能 · 本机运行（QQ 交流群 454707710）。 BSL 1.1（BUSL-1.1，非 OSI 开源许可； 0.32.1 及更早仍 
> L24: - **模型与运行**：经本机 **ComfyUI** 调用 **Qwen-Image 2.1 / 官方 Turbo**（图）、**Wan 2.2 / XT-5B 系列**（视频）与 **Qwen3-TTS**（语音），无需云端模

## 星数曲线

```mermaid
xychart-beta
    title "yanfei0725/dsh-qwen-paint 星数(近 13 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-09", "2026-12-10"]
    y-axis "stars" 35 --> 53
    line [36, 37, 38, 40, 43, 44, 45, 46, 48, 49, 51, 52, 52]
```

2026-11-11 36 → 2026-12-10 52（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `853df2b26f8b` · [字段定义](../../DATASET.md)*
