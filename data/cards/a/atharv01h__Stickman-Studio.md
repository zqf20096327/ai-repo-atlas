# atharv01h/Stickman-Studio

⭐ 74 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/atharv01h/Stickman-Studio) · [官网](https://stickmanstudio.netlify.app/) · 个人维护

**本地离线 AI 动画工作室：文本生成火柴人解说短视频**

面向 Windows 的本地生成式 AI 动画与自然语言视频编辑工作室：将主题或脚本转为带配音的火柴人动画或插画风格短片，用户可在 13 轨时间线上检查、擦洗和用英文自然语言（Scene Copilot）编辑场景。内嵌 llama-cpp-python 运行量化 GGUF 模型（Qwen3 1.7B/Qwen2.5 0.5B/Qwen3 4B），无模型权重时回退到本地语义规划；配音用 Kokoro-82M/Piper/SAPI，渲染走 CPU 或 NVENC。无需云 API 与账号，数据全部留在本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内嵌 llama.cpp GGUF 运行时，可从 Settings 下载量化模型，4 GB VRAM 内自动分配 GPU 层
- Scene Copilot 支持 16 种声明式编辑操作、代词消解与撤销/重做
- Kokoro-82M ONNX/Piper/SAPI 本地 TTS 配合 RMS 口型同步
- 11 维结构指纹加渲染帧感知哈希的去重复场景检查与 SQLite 视觉记忆

## 适用场景

- 从文本脚本离线生成解说类 Shorts/Reels 短视频
- 用自然语言指令直接修改场景与镜头
- 无网络或注重隐私的环境下批量渲染视频

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L19: > An autonomous, **100% local, free, offline generative AI animation & natural-language video editing studio** for 
> L44: Stickman Studio 3.0 transforms the platform from a fixed-template video generator into a complete offline AI animat
> L46: - 🤖 **Embedded In-Process `llama.cpp` GGUF Runtime (llm_manager.py)**:

## 星数曲线

```mermaid
xychart-beta
    title "atharv01h/Stickman-Studio 星数(近 21 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 4 --> 80
    line [10, 13, 14, 15, 16, 18, 20, 23, 24, 25, 28, 31, 32, 33, 39, 40, 59, 69, 70, 73, 74]
```

2026-11-24 10 → 2026-12-23 74（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c48747f0316d` · [字段定义](../../DATASET.md)*
