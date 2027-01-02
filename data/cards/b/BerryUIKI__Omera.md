# BerryUIKI/Omera

⭐ 106 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/BerryUIKI/Omera) · [官网](https://omera.berryuiki.com) · 个人维护 · 中文 README

**本地 AI 生成图像的素材库与提示词管理工作台**

基于 Tauri 2/Rust/Vue 3/SQLite 的本地图像库应用：索引本磁盘上数万张生成图，从文件内嵌元数据读取提示词、采样器、seed 与工作流 JSON，支持评分、标签、堆叠、对比与导出；可将图像拖回 ComfyUI/WebUI 还原工作流。内置 CLIP/SigLIP 本地语义搜索与 WD14 自动打标（ONNX 本地推理），默认离线运行。提供 Windows/macOS/Linux 签名安装包，另有 omera-cli 与 stdio MCP server 供脚本和 agent 访问同一库。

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

- 从文件读取 AUTOMATIC1111/ComfyUI/NovelAI/Fooocus 等平台的提示词与完整工作流 JSON
- 拖拽图像到 ComfyUI 画布可从该图元数据重建节点图
- CLIP/SigLIP 本地 ONNX 语义搜索与 WD14 设备端自动打标
- omera-cli 与 MCP server 以最小权限开放同一图库

## 适用场景

- 整理与检索本地数万张 Stable Diffusion 生成图
- 把历史生成图的参数和工作流还原回 ComfyUI/WebUI
- 按语义描述在本地离线搜图并批量导出去元数据副本

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L4: **A local asset manager and prompt studio for AI-generated images.**
> L6: Omera indexes 100,000+ generated images on your own disk, reads the prompt and parameters out of every file, and han
> L90: - **CLIP and SigLIP.** Semantic search through local ONNX embeddings, no service in the loop.

## 星数曲线

```mermaid
xychart-beta
    title "BerryUIKI/Omera 星数(近 6 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-22", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 101 --> 107
    line [103, 102, 103, 105, 106, 106]
```

2026-12-19 103 → 2027-01-02 106（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `c07450ced57f` · [字段定义](../../DATASET.md)*
