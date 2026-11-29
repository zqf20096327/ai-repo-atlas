# MehranMarxian/OpenLayer

⭐ 60 · TypeScript · MIT · 推送 2026-11-24 · [GitHub](https://github.com/MehranMarxian/OpenLayer) · [官网](https://mehran-ahmadi.com/OpenLayer/) · 个人维护

**本地跑 ComfyUI 的 Photoshop 插件：生成/修补/分层结果直接落回图层**

运行于 Photoshop 2024+ 的 UXP 面板插件，通过连接本机 ComfyUI 服务器调用本地模型，提供 16 个工具：文生图、指令编辑、 inpaint/outpaint、4x 放大与 SeedVR2 修复、背景移除、文本选择（SAM 3.1）、深度/线稿/法线贴图读取，以及把扁平图片拆回多图层的实验性 Unflatten。所有结果以真实命名图层写回文档，图像不上传云端。经 Adobe Exchange 或 .ccx 安装，另有 MCP Agent Bridge 可让 Claude/Codex 驱动面板。要求 8 GB+ 显存，目前为 beta，macOS 尚未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 16 个工具覆盖生成、编辑、修补、放大、分割图层，结果以真实可编辑图层写回
- 全程本地运行：模型与 ComfyUI 在用户自己的 GPU 上，无账号/订阅/上传
- Start here 卡片一键下载 FLUX.2 Klein 4B 并直接出图；支持 Qwen-Image 2.1（opt-in 研究许可）
- v0.50 支持粘贴自定义 ComfyUI 工作流并校验节点完整性；各工具经 MCP 暴露给 AI 助手

## 适用场景

- 在 Photoshop 里直接文生图/局部重绘，图层不压平
- 把单张照片拆成多个带透明度的图层便于后期编辑
- 离线环境用自有 GPU 做 AI 图像工作流

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5:  The free, open-source ComfyUI plugin for Photoshop.
> L62: **How it fits together:** ComfyUI is a free app that runs AI image models on your own graphics card.
> L77: |**Text to Image**|Generate a new layer from a prompt — or a transparent cut-out|

## 星数曲线

```mermaid
xychart-beta
    title "MehranMarxian/OpenLayer 星数(近 14 点)"
    x-axis ["2026-10-27", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 42 --> 61
    line [44, 45, 43, 48, 50, 51, 52, 54, 55, 57, 58, 59, 60, 60]
```

2026-10-27 44 → 2026-11-29 60（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `aa750dec073c` · [字段定义](../../DATASET.md)*
