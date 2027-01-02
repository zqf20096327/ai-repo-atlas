# phil-haderer/pxc

⭐ 392 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/phil-haderer/pxc) · 个人维护

**给 PhotoCraft 用户的本地生成式 AI 图像插件**

一个伴随 PhotoCraft（GIMP 分支）运行的本地图像生成应用：通过 ComfyUI 在本机 GPU 上调用文本生成图像、扩图、填充、移除、替换背景、协调光影、放大等功能，结果以新图层形式返回文档。支持 Ideogram 4.6、Qwen Image 2.1、Flux 系列等多个本地模型，内置 LLM 提示词增强与 SAM 3 抠图选择。仅支持本地模型，部分模型许可限制非商业使用。提供 Windows、Linux 安装包与 macOS 测试版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 种生成模式：文生图、扩图、填充、移除、换背景、协调、放大等
- 结果以新图层返回 PhotoCraft 文档，含可编辑蒙版
- 仅本地模型，经 ComfyUI 运行于用户 GPU
- 内置 LLM 提示词增强与 SAM 3 点击选择

## 适用场景

- 在 PhotoCraft 中以文字提示生成或扩展图像
- 对照片做局部填充、移除物体与背景替换
- 将贴入对象的光影协调到原图
- 用本地模型放大与细化低分辨率图片

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L9: **A companion app that brings Photoshop-style generative AI to PhotoCraft, running on your own PC.**
> L126: - **Supported models:** local only, they run in ComfyUI on your GPU.
> L143: - **Eleven generation modes** (what each does, with tips: Functions at a glance):

## 星数曲线

```mermaid
xychart-beta
    title "phil-haderer/pxc 星数(近 24 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 228 --> 388
    line [241, 255, 258, 260, 262, 268, 281, 289, 293, 295, 297, 303, 312, 316, 317, 319, 323, 327, 330, 332, 339, 366, 375, 375]
```

2026-12-04 241 → 2027-01-02 375（+134）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `aa53b34f36af` · [字段定义](../../DATASET.md)*
