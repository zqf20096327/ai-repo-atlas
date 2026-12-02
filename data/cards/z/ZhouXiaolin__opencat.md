# ZhouXiaolin/opencat

⭐ 72 · Rust · 推送 2026-11-20 · [GitHub](https://github.com/ZhouXiaolin/opencat) · [官网](http://www.catcut.cc) · 个人维护 · 中文 README

**给 agent 的 JSX 视频渲染 CLI：描述画面即出 MP4**

以 JSX 描述画面、布局与动画，Rust + Skia 渲染、FFmpeg 编码输出 MP4 或 PNG 单帧/序列；不需要浏览器、截图与显卡。可直接渲染 hyperframes 的 .html 工程，内置 CSS 引擎（tailwind 类编译）、GSAP 按帧求值、three 3D、Canvas/SKSL、多轨音频与 SRT 字幕。提供原生窗口预览、分块多进程渲染与 Docker 纯 CPU 镜像；部分 CSS 特性（::before/::after、mask-image、@keyframes）尚未支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令将 JSX/.html 工程渲染为 MP4 或 PNG 帧
- GSAP timeline 按帧求值，结果只取决于帧号
- Docker 镜像纯 CPU 渲染（ANGLE + SwiftShader），无需显卡与 X11
- 支持嵌套 composition、转场、多轨音频与 SRT 字幕

## 适用场景

- 让 agent 用代码生成宣传视频或动画短片
- 批量渲染 PNG 帧序列供后续处理
- 无显卡环境下用 Docker 渲染视频

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: 用 JSX 描述画面、布局与动画，Rust + Skia 渲染，FFmpeg 编码成 MP4。一条命令出片，
> L4: 不需要浏览器，不需要截图，也不需要显卡。

## 星数曲线

```mermaid
xychart-beta
    title "ZhouXiaolin/opencat 星数(近 5 点)"
    x-axis ["2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-12-02"]
    y-axis "stars" 70 --> 73
    line [71, 72, 71, 72, 72]
```

2026-10-30 71 → 2026-12-02 72（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `8bbbe7e174e6` · [字段定义](../../DATASET.md)*
