# dtaddis/HoloForge

⭐ 40 · Python · Apache-2.0 · 推送 2026-10-31 · [GitHub](https://github.com/dtaddis/HoloForge) · 个人维护

**本地将单张照片生成 Looking Glass 全息光栅图的转换工具**

在本地 ComfyUI 中调用 MiniMax H3 视频模型，以首尾帧模式加 360° 轨道 LoRA 生成绕场景环视的视频，再从环视帧中按视锥角度采样 48 个视图、打包为光栅拼图；连接 Looking Glass Portrait 时可直接生成播放视频并写入设备播放列表，无需 Looking Glass Studio。无设备时可用 --orbit-only 仅输出环视视频与视图图片。安装脚本基于 uv，渲染侧需 ComfyUI 与约 34 GB 模型文件，RTX 4090 24 GB 上一段 768p 轨道约 15 分钟。声明为早期原型，非 Looking Glass Factory 官方产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 FL2VA 首尾帧模式与轨道 LoRA 生成 360° 相机环绕，基于真实视图而非深度图变形
- 从 Portrait 校准文件读取视锥角度，生成正交立体拼图（默认 48 视图 40° 视角范围）
- 自动检测两类生成失败（背景未动/主体被动画化）并换种子重渲染一次
- 复现 Looking Glass Studio 的透镜着色器，自行编码 HEVC 播放文件并管理 Portrait 播放列表

## 适用场景

- 把手头照片转成 Looking Glass Portrait 可直接播放的全息视频
- 没有 Looking Glass 设备时生成可环视的轨道视频与逐视图图片
- 批量处理一个文件夹的照片并推送到 Portrait 播放列表

## 场景标签

`视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L3: HoloForge turns one ordinary photograph into a Looking Glass hologram, privately on your own
> L4: PC. It asks the MiniMax H3 video model,
> L7: photo over a depth map. With a Looking Glass Portrait plugged in, results go straight onto

## 星数曲线

```mermaid
xychart-beta
    title "dtaddis/HoloForge 星数(近 5 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-08", "2026-11-16", "2026-12-06"]
    y-axis "stars" 32 --> 41
    line [33, 35, 39, 40, 40]
```

2026-11-01 33 → 2026-12-06 40（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `9de9eba36fe2` · [字段定义](../../DATASET.md)*
