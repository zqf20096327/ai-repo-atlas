# Promptlab37/PocketComfy

⭐ 11 · Kotlin · NOASSERTION · 推送 2026-12-07 · [GitHub](https://github.com/Promptlab37/PocketComfy) · 组织维护

**自托管 ComfyUI 的 Android/网页客户端：文生视频、图像、音乐与 3D**

由两部分组成：Android 客户端与 PC 端服务程序，二者用同一 Kotlin 代码构建 ComfyUI 工作流图。PC 安装器一键部署 Python、Git、ComfyUI 0.46.1 及各节点，提供端口 8197 的网页界面，按卡片下载模型；手机通过 APK 或 Tailscale 远程接入，也可直连任意 ComfyUI 服务器。功能覆盖文生视频/图像、图像编辑、修补扩图、换脸、超分、配乐、语音、3D 模型生成；分镜与提示词默认由本地模型生成，可选改用用户自己的 Claude Code 账户。代码许可证为 FSL-1.1-MIT，仓库不含任何模型权重。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Android 应用与 PC 网页端共用同一 Kotlin 工作流构建代码
- PC 安装器自动部署 ComfyUI、Python、Git 与节点，无需管理员权限或预装 Python
- 按卡片组织模型下载，显示大小与许可证信息
- 语音与聊天功能基于本地模型（Higgs Audio、Fish Audio Drama 3、llama.cpp）

## 适用场景

- 用手机远程控制家里 GPU 电脑生成视频与图像
- 在本地环境跑文生图/文生视频而不上传数据
- 从一张照片生成带纹理的 3D 模型
- 分镜到成片的视频流水线制作

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L9: Androidí appka a webové rozhraní pro tvůj vlastní počítač s ComfyUI. Žádný cloud, žádné předplatné, žádná data
> L105: - 🏠 **100 % lokálně.** Práci dělá tvůj počítač; appka a web jen zadávají úlohy a zobrazují výsledky.
> L116: - 🔊 **Hlasy a Chat** na tvém počítači: Higgs Audio, Fish Audio Drama 3, llama.cpp.

## 星数曲线

```mermaid
xychart-beta
    title "Promptlab37/PocketComfy 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-07 10 → 2026-12-11 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `f214187e42ca` · [字段定义](../../DATASET.md)*
