# amagimedia/avplumber

⭐ 53 · C++ · AGPL-3.0 · 推送 2026-11-27 · [GitHub](https://github.com/amagimedia/avplumber) · 组织维护

**给流媒体开发者用的基于 libav 的实时处理图框架**

avplumber 是一个基于有向无环图的实时音视频处理框架，节点大多基于 FFmpeg 的 libavcodec/libavformat/libavfilter，支持通过 TCP 文本协议在运行时动态重配图、无锁队列异步传输、一次编码多路输出、时间戳连续性与音画同步维护、输入断流时插入兜底画面等。可通过 Docker 或在 Ubuntu 上从源码构建，也可编译为静态库供应用链接（含 OBS 源插件示例）。不支持字幕（受底层库 avcpp 限制），正在向 Rust 重构。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图可在运行时通过文本 API 动态重配
- GPU 视频混合器：Preview/Program、T-bar 过渡、DSK、AUX 监视
- DMA-BUF 输入：通过 EGL 将 Chromium 浏览器图形导入 CUDA
- 可选启用神经网络绘制/跟踪/重构图节点（NEURAL_NET=1，推理节点在树外）

## 适用场景

- 搭建转码与过滤链路替代直接调用 FFmpeg 命令
- 监控输入流健康度（速度、实际 FPS、音频电平）
- 构建直播导播场景的视频混合与预览/节目切换
- 开发自定义音视频处理节点并快速原型化

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: avplumber is a graph-based real-time processing framework. Graph can be reconfigured on the fly using a text API. Mo
> L116: - NEURAL_NET=1: enable retained neural drawing, tracking, and reframing nodes. Model inference nodes and their Ten
> L7: * Generic GPU composition: source-paced and clocked layers, geometry, effects and moves, with no AI dependency.

## 星数曲线

```mermaid
xychart-beta
    title "amagimedia/avplumber 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-22", "2026-12-01"]
    y-axis "stars" 49 --> 54
    line [50, 52, 50, 52, 53, 53]
```

2026-10-29 50 → 2026-12-01 53（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `e0c2a2fbf098` · [字段定义](../../DATASET.md)*
