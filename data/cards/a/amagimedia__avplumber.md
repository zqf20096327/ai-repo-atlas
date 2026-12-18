# amagimedia/avplumber

⭐ 53 · C++ · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/amagimedia/avplumber) · 组织维护

**基于 libav 的实时图式音视频处理框架，供流媒体开发者构建转码/滤波链**

avplumber 是一个图式实时处理框架，节点间以无锁队列连接，多数节点基于 FFmpeg 的 libavcodec/libavformat/libavfilter；处理图可通过 TCP 文本协议在运行时重配置。支持一次编码多路输出、多线程滤波、时间戳连续性与音画同步、输入中断时插入备用画面。可编译为静态库供应用链接（含 OBS 源插件示例），另有 Rust 重构分支进行中。字幕不支持（avcpp 限制）。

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

- 处理图可通过文本协议在运行时动态重配置
- 通用 GPU 合成与 GPU 视频混合器（Preview/Program、T-bar 过渡、DSK）
- DMA-BUF 输入：经 EGL 将 Chromium 浏览器画面导入 CUDA 并保留 alpha
- 支持编译为静态库，提供 OBS 源插件等 CMake 集成示例

## 适用场景

- 搭建可动态重配置的实时转码与滤波管线
- 混合浏览器画面与视频源做直播合成
- 实现逐帧定位、变速与倒放的点播回放
- 监控输入流健康状况（速度、FPS、音频电平）

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L3: avplumber is a graph-based real-time processing framework. Graph can be reconfigured on the fly using a text API. Mo
> L116: - NEURAL_NET=1: enable retained neural drawing, tracking, and reframing nodes. Model inference nodes and their Ten

## 星数曲线

```mermaid
xychart-beta
    title "amagimedia/avplumber 星数(近 3 点)"
    x-axis ["2026-11-19", "2026-11-22", "2026-12-18"]
    y-axis "stars" 51 --> 54
    line [52, 53, 53]
```

2026-11-19 52 → 2026-12-18 53（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b37eef2cd44a` · [字段定义](../../DATASET.md)*
