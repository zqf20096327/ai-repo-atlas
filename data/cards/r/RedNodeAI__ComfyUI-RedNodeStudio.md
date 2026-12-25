# RedNodeAI/ComfyUI-RedNodeStudio

⭐ 22 · JavaScript · NOASSERTION · 推送 2026-11-29 · [GitHub](https://github.com/RedNodeAI/ComfyUI-RedNodeStudio) · [官网](https://civitai.red/user/RedNodeAI) · 个人维护

**ComfyUI 单面板图像工作台：提示词到成图保存全流程**

ComfyUI 的自定义节点集合，将渲染、编辑、绘制、放大与保存整合进一个多标签 Workspace，覆盖 65 个节点且无 pip 依赖。按模型家族（Krea 2、Qwen Image 2.1、Z-Image、Anima、SDXL/Illustrious/Pony）一键从用户本地文件夹装配模型、文本编码器与 VAE；提供遮罩局部重绘、Hero Creator 人脸头照提取与身份场景迁移、22 种相机效果、VRAM 上限控制，以及按日期/种子/模型归档保存并记录 prompt 与哈希。Windows 提供 bat 一键安装脚本，其他环境经 ComfyUI Manager 或 git clone。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单面板完成提示词、LoRA、Paint 局部重绘、Detailer、Post FX 与保存
- 按模型家族一键装配 rig，可保存多套并点击切换
- VRAM 上限设置，使大模型在显存较小的 GPU 上运行
- Hero Creator 从照片生成正面头照并用 Krea 2 Identity 迁移到任意场景

## 适用场景

- 在不摆节点连线的情况下用 ComfyUI 生成和修整图片
- 在小显存显卡上运行大模型工作流
- 从一张人像照片把同一个人放进新场景
- 按日期/种子/模型归档生成图并保留完整参数溯源

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L4: single node in ComfyUI, on Krea 2, Qwen Image 2.1, Z-Image, Anima, SDXL, Illustrious or Pony.
> L55: place. You pick a model, write a prompt, press Generate, and the render, the detail pass, the look
> L108: what is on the card. Set a VRAM limit and the Workspace works out what the run needs and holds it

## 星数曲线

```mermaid
xychart-beta
    title "RedNodeAI/ComfyUI-RedNodeStudio 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-25"]
    y-axis "stars" 17 --> 23
    line [18, 19, 20, 21, 22, 22]
```

2026-11-26 18 → 2026-12-25 22（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `81e16b8c9a88` · [字段定义](../../DATASET.md)*
