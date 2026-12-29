# AncientShadowSpiral/deep-live-cam

⭐ 20 · MIT · 推送 2026-12-27 · [GitHub](https://github.com/AncientShadowSpiral/deep-live-cam) · 个人维护

**Windows 便携版 Deep Live Cam 实时视觉管线桌面工具包**

以自包含 x64 文件夹形式分发的 Deep Live Cam Windows 便携构建：免安装、支持多副本并排运行，配置 profile 与缓存保存在包根目录下，支持 JSON 配置热重载、可选 GPU 后端（驱动缺失时回退 CPU）、扩展模块目录、日志目录与 SHA-256 校验发布。功能层面按搜索标签涉及实时 face-swap、webcam、videocall 流水线；具体模型与推理细节未在 README 正文展开，仅以 insightface、onnx、cuda 标签体现。提供 ZIP 构建下载页。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自包含 x64 便携包，无安装器、不改系统
- JSON profile 热重载与本地 profile 存储，支持多副本并排
- GPU 后端可选，驱动缺失时软回退 CPU 路径
- 发布资产附带 SHA-256 校验和

## 适用场景

- Windows 10/11 上运行实时换脸/视觉管线工具
- 多版本并排安装与本地配置隔离
- 无管理员权限的免安装部署

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L9: Deep Live Cam ships as a self-contained x64 folder aimed at clean installs on Windows 10 and Windows 11. Profiles an
> L11: The project layout keeps media assets, profiles and logs in separate folders under the install root. Hot-reload con
> L101: `utility` · `webcam` · `face-swap` · `gpu` · `open-source` · `videocall` · `cuda` · `streaming` · `realtime` · `ai

## 星数曲线

```mermaid
xychart-beta
    title "AncientShadowSpiral/deep-live-cam 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-28 20 → 2026-12-29 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `3debf0ed07ed` · [字段定义](../../DATASET.md)*
