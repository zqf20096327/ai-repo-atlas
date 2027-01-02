# SenseTime-FVG/Code2Omni

⭐ 3 · JavaScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/SenseTime-FVG/Code2Omni) · [官网](https://lucy-0207.github.io/Code2Omni/index.en.html) · 组织维护 · 中文 README

**面向 agent 的多模态创作 Skill：SVG 统一表达图像/动画/语音/音乐**

Code2Omni 是一个可加载到现有模型（如 Codex）的多模态创作 Skill，无需针对其专项训练。以统一 SVG 表示与共享时间线组织图像、动画、旁白、音乐与音效，支持两条工作流：生成新的 SVG 插画、SVG 动画（2D/3D）、MDCT 本地合成的普通话旁白、音效/音乐编排及音视频一体内容；或将音频/图像/乐谱转换为可编辑 SVG。输出 SVG、WAV、HTML，支持 MP4 导出。安装需 Node.js 22.13+；MP4 导出需 FFmpeg 与 sharp，原生 3D 导出需 C++17 编译器；浏览器预览无需 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 SVG 表示与共享时间线，联动语音、音符与视觉事件
- 生成与转换两类工作流：音频/图像/乐谱（MusicXML、图片、PDF）转可编辑 SVG
- 普通话旁白通过本地合成 MDCT 音频帧生成，保留词位与音量控制
- 以 Skill 形式加载到现有模型，无需专项训练，预览无需 API key

## 适用场景

- 让 agent 按描述生成带旁白与音效的动画或音视频作品
- 把已有录音、图片或乐谱转成可编辑的 SVG 场景
- 对生成结果继续对话式修改颜色、节奏、语速并导出 MP4

## 场景标签

`代码生成` `多模态` `图像生成` · 领域:编码与开发

## 证据(README 行号)

> L7: **Code2Omni is a multimodal creation Skill.** A unified SVG representation and shared timeline bring images, animati
> L51: These steps use Codex. Install Node.js 22.13 or later; the browser preview does not require npm project dependencie
> L74: Start a new Codex session in that project. Give the subject and duration, describe how the visuals and sound should

## 星数曲线

```mermaid
xychart-beta
    title "SenseTime-FVG/Code2Omni 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `80d8d25366a4` · [字段定义](../../DATASET.md)*
