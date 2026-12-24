# zhu-j-faceonlive/diffusers.js

⭐ 282 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/zhu-j-faceonlive/diffusers.js) · [官网](https://huggingface.co/spaces/Zhu-FaceOnLive/diffusers.js) · 个人维护

**在浏览器中用 WebGPU 生成图像/视频/音乐的库**

基于 WebGPU 在用户本地 GPU 上运行扩散模型的 JavaScript 库（非官方社区 fork），权重从 Hugging Face Hub 下载并由浏览器缓存，提示词与生成结果不离开设备。支持文生图、图像编辑、放大、文生视频、文生音乐，API 与 Python Diffusers 对齐。要求 Chrome/Edge 桌面端与 HTTPS 或 localhost，不支持 Node.js；包为 preview 版，API 尚未稳定。库为 Apache 2.0，各模型有独立许可，部分非商用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 浏览器内运行，无服务器、无 API key，权重由浏览器缓存
- 文生图/编辑/放大/文生视频/文生音乐统一 API
- checkAvailability 在下载前检测设备能否运行模型
- 提供单文件示例与 React/Next.js/Vue 等框架集成指南

## 适用场景

- 在不搭建后端的网页应用里加入 AI 生成功能
- 对隐私敏感场景在用户设备本地生成图像
- 为前端项目添加图像编辑、放大、视频或音乐生成

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Run diffusion models on the user's own GPU with WebGPU. No server, no API key, no per-image bill.**
> L26: - **More than images.** Text to image, image editing, upscaling, text to video and text to music, all in one packag

## 星数曲线

```mermaid
xychart-beta
    title "zhu-j-faceonlive/diffusers.js 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 12 --> 306
    line [36, 130, 203, 282]
```

2026-12-21 36 → 2026-12-24 282（+246）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6acc822900aa` · [字段定义](../../DATASET.md)*
