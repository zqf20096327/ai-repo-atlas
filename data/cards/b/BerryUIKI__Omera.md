# BerryUIKI/Omera

⭐ 103 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/BerryUIKI/Omera) · [官网](https://omera.berryuiki.com) · 个人维护 · 中文 README

**本地 AI 生成图的资产管理器与提示词工作室**

基于 Tauri 2 + Rust + Vue 3 + SQLite 的桌面应用，索引本地磁盘上 10 万+ 张 AI 生成图像，从文件内读取提示词、采样器、seed 与完整 workflow JSON，支持网格/瀑布流/表格视图、评分打标、连拍堆叠与对比。检索端内置本地 ONNX 运行的 CLIP/SigLIP 语义搜索与 WD14 自动打标；可将图像拖回 ComfyUI 画布重建节点图。默认离线运行，提供 Windows/macOS/Linux 签名安装包与源码构建路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 PNG EXIF/JSON 读取提示词与完整 workflow 元数据，支持 A1111/ComfyUI/NovelAI 等格式
- 本地 ONNX 运行 CLIP/SigLIP 语义搜索与 WD14 自动打标，无在线服务
- 拖拽图像到 ComfyUI 画布从元数据重建节点图
- S3/WebDAV 快照备份与多线程批量导出（含元数据剥离）

## 适用场景

- 整理和管理本地大量的 Stable Diffusion / ComfyUI 生成图
- 找回某张图当初的提示词和参数并送回 ComfyUI 复现
- 用自然语言语义搜索本地图库、按相似构图找图
- 给图库做评分、标签、堆叠和批量导出

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L6: Omera indexes 100,000+ generated images on your own disk, reads the prompt and parameters out of every file, and han
> L90: - **CLIP and SigLIP.** Semantic search through local ONNX embeddings, no service in the loop.
> L76: - **Drag to ComfyUI.** Drop a card on the ComfyUI canvas and the node graph is rebuilt from that image's own metada

## 星数曲线

```mermaid
xychart-beta
    title "BerryUIKI/Omera 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 101 --> 104
    line [103, 102, 103, 103]
```

2026-12-19 103 → 2026-12-23 103（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `5644853a68cc` · [字段定义](../../DATASET.md)*
