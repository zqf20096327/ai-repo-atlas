# ankit1063/HandDive

⭐ 5 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/ankit1063/HandDive) · 个人维护

**手势+语音全本地方案：用摄像头手势和本地模型操控 Windows 电脑**

一个原生 Rust 桌面应用，通过摄像头手势（移动、点击、拖拽、滚动）和语音命令驱动 Windows。手势追踪由 ONNX 手部模型完成（3 ms/帧）；语音与屏幕理解由本地模型处理：LFM3-Omni 听音频、读截图，LFM3-1.7B 回答问题与规划步骤，laya-cua/laya-browser 判断下一步与点击元素，全部经 llama.cpp 运行在 NVIDIA CUDA GPU 上，无需云与 API key。屏幕读取结合截图、UI Automation 树与本地 OCR；危险步骤需手势确认。带 3D 口型同步头像 Ava（可选）。安装依赖 NVIDIA GPU；提供二进制与源码构建方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 摄像头手势控制光标：捏合点击/拖拽、双指滚动、响指组合打开应用
- LFM3-Omni 直接听音频读屏幕，llama.cpp + CUDA 本地推理，无 API key
- 屏幕读取组合截图、UI Automation 树与本地 OCR，按元素点击
- 危险步骤需 👍 确认，移动鼠标/Esc Esc 随时接管或停止

## 适用场景

- 不用键盘鼠标，用手势和语音操控 Windows 完成日常操作
- 无网络或不愿把屏幕内容发到云端的本地自动化
- 需要语音+手势双手并用的辅助操作场景

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: A native Rust desktop app that lets you drive Windows with easy hand gestures from your webcam, finger
> L11: - LFM3-Omni-2B is the **ears and eyes**: it hears a command in
> L88: architecture, so llama.cpp on CUDA stays the runtime.

## 星数曲线

```mermaid
xychart-beta
    title "ankit1063/HandDive 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-21 4 → 2026-12-23 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `14499fd38b09` · [字段定义](../../DATASET.md)*
