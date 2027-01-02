# ZhouXiaolin/opencat

⭐ 71 · Rust · 推送 2026-12-26 · [GitHub](https://github.com/ZhouXiaolin/opencat) · [官网](http://www.catcut.cc) · 个人维护 · 中文 README

**为 agent 提供 HTML 动画离线渲染为确定性 MP4 的运行时**

OpenCat 是面向 HyperFrames 类 HTML 视频框架的兼容运行时，直接读取 HTML 入口或前端构建产物并离线渲染为 MP4/PNG 序列，无需修改项目源码。提供桌面（Rust + Skia/ANGLE/wgpu）与浏览器（wasm + WebCodecs）两条执行路径，共享同一 core；每帧为时间纯函数 f(t)，直接、乱序与重复渲染输出一致。通过 cargo 从源码构建，支持 GPU 与 CPU（SwiftShader）两种图形后端，附带桌面预览与渲染对拍脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 桌面引擎与浏览器 wasm 引擎复用同一 core，op stream 跨端传输绘制指令
- 确定性逐帧渲染：帧输出只由帧号与输入资源决定，`@omp` 并行与串行输出逐字节一致
- 实现 HTML/CSS 布局、V8 脚本、GSAP 时间线、WebGL2/WebGPU 录制重放与 FFmpeg/H.264/AAC 编码
- 支持 GPU 硬件与 CPU SwiftShader 两种执行路径，可无界面进程完整渲染

## 适用场景

- 把现有 HTML/GSAP 动画项目离线渲染成 MP4 视频
- 让 agent 生成的 HTML 页面批量输出视频文件
- 无头服务器环境逐帧渲染并输出 PNG 序列

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: OpenCat 是一个面向 HyperFrames 等 HTML 视频框架的兼容运行时。它直接运行项目，并把项目渲染为确定性 MP4。
> L22: OpenCat 把浏览器中的交互式动画转换为离线的逐帧渲染管线。core 不依赖窗口、浏览器或平台 API。core 输出自足的绘制指令流，执行宿主负责资源加载、解码、绘制与编码。引擎可以在无界面进程中完整渲染视频。
> L126: - `packages/create-opencat/`：Vite + Tailwind 项目脚手架。构建后自动调用 `opencat render`。

## 星数曲线

```mermaid
xychart-beta
    title "ZhouXiaolin/opencat 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-17", "2027-01-02"]
    y-axis "stars" 70 --> 73
    line [72, 71, 71]
```

2026-12-04 72 → 2027-01-02 71（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `443ae0edcd5e` · [字段定义](../../DATASET.md)*
