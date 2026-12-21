# kylan11/freedom-dive

⭐ 3 · Rust · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/kylan11/freedom-dive) · 个人维护

**Linux/Hyprland 用户的本地全双工语音桌面操控副驾驶**

面向 Linux + Wayland + Hyprland 的桌面副驾驶：将屏幕画面与 PipeWire 麦克风音频流式输入本地多模态模型 Qwen3-Omni-30B-A3B 与本地 GUI 定位模型 GUI-Owl 1.5 2B，据语音或文字指令点击、拖拽、滚动、输入或在悬浮胶囊中回复，可中途打断。含 Preview/Drive 两级模式、危险命令拦截、面板遮挡与确认机制。限制：需 24 GB+ VRAM、Hyprland 合成器与 PipeWire，Rust+C++17 源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地多模态模型流式读取屏幕与麦克风，全双工语音交互
- GUI-Owl 定位无标签小控件并二次校验文字内容
- Preview 模式只观察不动指针；Drive 模式带确认与危险命令拦截
- C++ 引擎直连 libmtmd 维护滚动音视频 KV 缓存

## 适用场景

- 语音说一句话就让程序代我操作 Hyprland 桌面
- 不打断手头工作时让助手帮我点按钮、关标签页
- 在无网络或不出数据的环境里离线自动化桌面操作

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L9: **A 100% local, native audio-and-screen desktop copilot for Linux & Hyprland.**
> L18: Freedom Dive streams your live Wayland displays and PipeWire microphone straight into a local multimodal omni model

## 星数曲线

```mermaid
xychart-beta
    title "kylan11/freedom-dive 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `e98b75f45949` · [字段定义](../../DATASET.md)*
