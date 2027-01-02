# BerryUIKI/Omera

⭐ 106 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/BerryUIKI/Omera) · [官网](https://omera.berryuiki.com) · 个人维护 · 中文 README

**本地 AI 生图素材库与提示词工作室，索引与检索生成图**

基于 Tauri 2/Rust/Vue 3/SQLite 的桌面应用，索引本地磁盘上的 AI 生成图像并从文件内读取提示词与生成参数（支持 AUTOMATIC1111/ComfyUI/NovelAI/Fooocus 等来源的元数据解析），提供虚拟化画廊、评分/标签/堆叠、CLIP 与 SigLIP 2 本地语义搜索、WD14 本地自动打标、模型管理、S3/WebDAV 备份导出；可将图像的 workflow 拖回 ComfyUI 或 WebUI 重建节点图。默认离线运行，Apache-2.0。1.1 版提供 omera-cli 与 stdio MCP 服务器供脚本与 agent 访问同一库。安装器覆盖 Windows/macOS/Linux，源码构建需 Node.js+Rust 工具链。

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

- 从 PNG/EXIF/JSON 读取提示词、sampler、seed、workflow 等元数据
- 本地 ONNX 的 CLIP/SigLIP 2 语义搜索与 WD14 自动打标，无在线服务
- 拖拽图像到 ComfyUI 画布重建节点图，或到 WebUI PNG Info 还原参数
- omera-cli 与 MCP 服务器以最小权限开放库访问

## 适用场景

- 整理几十万张本地 AI 生图输出并按提示词参数检索
- 找回旧图的 prompt 与参数直接送回 ComfyUI 复现
- 离线环境下对图像库做语义搜索与自动打标

## 场景标签

`提示工程` `语义搜索` · 领域:Agent 开发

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `86fe20c6b972` · [字段定义](../../DATASET.md)*
