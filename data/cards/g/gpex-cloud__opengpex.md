# gpex-cloud/opengpex

⭐ 10 · TypeScript · GPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/gpex-cloud/opengpex) · [官网](https://gpex.cloud) · 组织维护

**浏览器端开源图像编辑器，含图层编辑与可选 AI 工具**

基于 WebGPU 渲染引擎、完全在浏览器中运行的图像编辑器，编辑过程无服务端处理。核心功能包括多层合成、16 种混合模式、无损橡皮擦（以蒙版而非破坏像素方式实现）、曲线/色阶等调整面板、5 种选区工具及 GIF/RAW/HEIC/AVIF 等格式支持。AI 工具为可选客户端组件：模型按需从 HuggingFace 下载并本地缓存，图像数据不出设备，另支持连接本地/远程 ComfyUI 与 OpenAI 兼容 API。以 Next.js/React Web 应用形式提供，需 Node.js 20+ 与 pnpm 从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- WebGPU 渲染引擎，支持 100MP+ 文档的交互式编辑与导出
- 非破坏性编辑：存储编辑操作而非烘焙像素，撤销/重做不损画质
- 可选客户端 AI：背景移除（RMBG 1.4/InSPyReNet）、SAM 2.1 分割、LaMa 修复、Real-ESRGAN 超分
- 插件化架构，工具/面板/效果均为插件，支持 ZIP 运行时安装

## 适用场景

- 在浏览器中对照片做多图层编辑与调色
- 本地运行 AI 模型移除图片背景或修复物体
- 通过 ComfyUI 桥接执行自定义生成工作流

## 场景标签

`图像生成` `目标检测` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5:  Open-source, browser-native image editor built on a WebGPU rendering engine
> L6:  Non-destructive editing · Plugin architecture · Optional client-side AI
> L29: OpenGPEX runs entirely in the browser — no server-side processing is involved in editing.
> L65: ### AI Tools (Optional, Client-Side)

## 星数曲线

```mermaid
xychart-beta
    title "gpex-cloud/opengpex 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-10"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-04 10 → 2026-12-10 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `c52d4aa7e45b` · [字段定义](../../DATASET.md)*
