# nguyenminhhieu19nht/Echapic-Art

⭐ 3 · JavaScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/nguyenminhhieu19nht/Echapic-Art) · [官网](https://nguyenminhhieu19nht.github.io/Echapic-Art/) · 个人维护

**Windows 本地私有图像编辑器：GPU 上跑 ComfyUI+Qwen 做图生图**

面向 Windows 用户的本地图生图照片编辑器，在自己 GPU 上运行 ComfyUI 与 Qwen Image 2.1，核心工作流为保留主体细节的区域 inpaint、扩图 outpaint 与 CIELAB 颜色匹配，另提供 SAM 3.1 物体选择、BiRefNet 背景抠图、文生图与 VLM 参数规划四种模式的辅助能力。通过 PWA 界面访问，支持经 Tailscale 从手机连接，服务器默认监听 127.0.0.1。提供感知硬件的 Windows 安装脚本与 RTX 3050 6GB 实测基准；README 声明 ControlNet Canny 因上游兼容性问题处于锁定状态，PuLID/InstantID 不受支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四种编辑模式：Manual/Direct/Automatic/Text-to-Image
- Token Lock 与 Password Lock 双可选锁，PBKDF2-SHA256 存储
- 感知 GPU/VRAM 的 Windows 安装脚本与 RTX 3050 6GB 实测基准
- 手机经 Tailscale 专属网络访问，服务默认监听 127.0.0.1

## 适用场景

- 在本地 GPU 上做私密的照片 inpaint 和扩图
- 通过手机 PWA 在自己的 Tailscale 网络里远程编辑照片
- 低显存（6GB）环境下运行本地图像生成与编辑

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L10: **Local, private Image-to-Image photo editing for Windows.** Echapic Art runs ComfyUI + Qwen Image 2.1 on your own 
> L24: |**What**|A private **image-to-image** editor: keep the photo's identity and detail, paint a region to inpaint, exp
> L33: Echapic Art is built around **editing an image you already have**. The main workflow is image-to-image: keep the su

## 星数曲线

```mermaid
xychart-beta
    title "nguyenminhhieu19nht/Echapic-Art 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `975bb0499e88` · [字段定义](../../DATASET.md)*
