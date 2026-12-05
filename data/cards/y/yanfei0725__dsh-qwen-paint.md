# yanfei0725/dsh-qwen-paint

⭐ 51 · JavaScript · NOASSERTION · 推送 2026-11-27 · [GitHub](https://github.com/yanfei0725/dsh-qwen-paint) · [官网](https://yanfei0725.github.io/dsh-qwen-paint/) · 个人维护 · 中文 README

**DSH 本机生图/视频/TTS 插件：经 ComfyUI 本地生成**

面向 DSH（DeepSeek Harness）宿主的插件，在对话中提供文生图、多参考图编辑、局部重绘、四向扩图、高清放大、文/图生视频、Qwen3-TTS 语音合成、图→音→视频混合与 PPTX 草稿生成等工具。生成经本机 ComfyUI 调用 Qwen-Image / Wan 2.2 / Qwen3-TTS 权重，数据仅走 127.0.0.1 回环，无需 API 密钥。支持 NVIDIA / Intel Arc / AMD 显卡与核显共享内存、8 GB 低内存档与五档 CPU 加速；生成历史用 SQLite 持久化（Node >= 22.5）。模型权重默认不自动下载。0.33.0 起许可为 BSL 1.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- draw_image / generate_video / generate_speech 等工具在对话内完成生图、视频与配音
- 仅本机回环通信，lib/net-guard.js 代码层强制，无需 API 密钥
- 角色参考策略按后端 /object_info 能力协商，未启用时工作流逐字节不变
- 自动识别 AVX2 / AVX512 指令集并给五档 CPU 加速（含 --cpu 强制纯 CPU）

## 适用场景

- 在本机离线生成图片、视频和配音短片
- 圈选重绘、移除物体、四向扩图等图片二次编辑
- 给老机器或核显机器找可跑的低显存生成档位
- 检索并复用历史生成记录里的图片继续编辑

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L3: DSH 插件 / DeepSeek Harness：视频 / 生图 / TTS / PPT 全能 · 本机运行（QQ 交流群 454707710）。 BSL 1.1（BUSL-1.1，非 OSI 开源许可； 0.32.1 及更早仍 
> L22: |文生图|`draw_image`|按提示词出图，成品落盘并直接显示在会话里|
> L37: - **模型与运行**：经本机 **ComfyUI** 调用 **Qwen-Image 2.1 / 官方 Turbo**（图）、**Wan 2.2 / XT-5B 系列**（视频）与 **Qwen3-TTS**（语音），无需云端模

## 星数曲线

```mermaid
xychart-beta
    title "yanfei0725/dsh-qwen-paint 星数(近 16 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-05"]
    y-axis "stars" 18 --> 54
    line [27, 21, 34, 35, 36, 37, 38, 40, 43, 44, 45, 46, 48, 49, 51, 51]
```

2026-11-02 27 → 2026-12-05 51（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `a6145b24be43` · [字段定义](../../DATASET.md)*
