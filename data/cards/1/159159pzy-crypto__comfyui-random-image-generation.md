# 159159pzy-crypto/comfyui-random-image-generation

⭐ 19 · Python · MIT · 推送 2026-11-15 · [GitHub](https://github.com/159159pzy-crypto/comfyui-random-image-generation) · 个人维护 · 中文 README

**连接本机 ComfyUI 的随机生图工作台：提示词池与批量生成**

一个连接已有本机 ComfyUI（默认 127.0.0.1:8188）的浏览器工作台，将五池随机选词（角色/服装/姿势/背景/表情）、LoRA 管理、批量队列（每批 1–1000 张）、多阶段放大后处理、历史复现与收藏整理放在同一界面，仅面向本机单用户。需预先运行支持 Anima 的 ComfyUI 及 LoRA Manager、Anima Tools、KJNodes 节点和三个 Anima 模型文件；本项目自身只需 Python 3.11+，通过 Install.ps1 建 .venv，无需 Node.js 或前端构建，Windows PowerShell 启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五池随机：每池可关闭/随机池/固定，支持固定角色探索动作场景组合
- 批量与队列：每批 1–1000 张、最多 20 个等待任务，可按原种子复现或同词变体
- LoRA 管理：多 LoRA 独立启停与权重、触发词绑定角色、风格预设
- 可选放大链路：像素高清、潜空间放大、脸部细化、SeedVR2、N 卡 VSR、DLSS

## 适用场景

- 固定喜欢的角色和画风，随机组合动作场景连续抽卡
- 批量生成后按提示词和内容筛选整理收藏夹
- 管理多个 LoRA 的权重与触发词并保存成风格预设
- 对生成的图按需逐步开启放大和细化后处理

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L16: > **本项目需要 ComfyUI。** 请先准备能运行 Anima 的本机 ComfyUI，并在使用 WebUI 时保持它运行。
> L26: Anima Random WebUI 连接已有的本机 ComfyUI，把五池选词、LoRA、批量生成、放大和作品历史放进同一个浏览器工作台。选好候选范围与风格后，就可以连续探索人物、动作和场景的不同组合。
> L29: > 本项目是 Comfy Image Atelier 的精简分支，专注于 **Anima 随机生图**。剔除了 Krea 2、单图工作台、图生图、AI 助手、图片反推和 EXE 启动器等功能。

## 星数曲线

```mermaid
xychart-beta
    title "159159pzy-crypto/comfyui-random-image-generation 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-29", "2026-12-04", "2026-12-23"]
    y-axis "stars" 15 --> 20
    line [16, 17, 18, 19, 19]
```

2026-11-24 16 → 2026-12-23 19（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `f498a1a93b7f` · [字段定义](../../DATASET.md)*
