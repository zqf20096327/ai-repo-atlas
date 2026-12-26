# BerryUIKI/Omera

⭐ 103 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/BerryUIKI/Omera) · [官网](https://omera.berryuiki.com) · 个人维护 · 中文 README

**本地 AI 生图资产管理与提示词工作室，索引十万级图片**

基于 Tauri 2 / Rust / Vue 3 / SQLite 的桌面应用，对本地图库中的 AI 生成图片建立索引，从文件本身读取提示词、采样器、seed 及完整工作流 JSON，支持 ComfyUI/WebUI/NovelAI/Fooocus 等输出的元数据解析。提供虚拟化画廊、评分标签、堆叠比较、本地 ONNX 的 CLIP/SigLIP 语义搜索与 WD14 自动打标、模型管理、S3/WebDAV 备份及导出。默认离线运行，Apache-2.0。1.1 版附带 omera-cli 与 stdio MCP 服务器供脚本和 agent 访问同一数据库。安装为各平台签名安装包，也可从源码构建。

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

- 从 PNG/EXIF/JSON 等文件内嵌元数据恢复提示词与完整工作流参数
- 拖拽图片到 ComfyUI 画布可从其元数据重建节点图
- 本地 ONNX 嵌入的 CLIP/SigLIP 语义搜索与 WD14 自动打标，无在线服务
- omera-cli 与 stdio MCP 服务器以最小权限开放图库给脚本与 agent

## 适用场景

- 管理本地数万张 AI 生成图片，检索、评分、打标而不复制文件
- 找回历史生成图的提示词与参数并回传 ComfyUI 复现
- 用语义搜索按内容而非文件名找图
- 通过 MCP 让 agent 访问本地图片库元数据

## 场景标签

`图像生成` `语义搜索` · 领域:内容生成

## 证据(README 行号)

> L6: Omera indexes 100,000+ generated images on your own disk, reads the prompt and parameters out of every file, and han
> L41: - **CLI and MCP for agents.** `omera-cli` opens `omera.db` directly for scripts (`--json`, stable exit codes) and `
> L90: - **CLIP and SigLIP.** Semantic search through local ONNX embeddings, no service in the loop.

## 星数曲线

```mermaid
xychart-beta
    title "BerryUIKI/Omera 星数(近 4 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-22", "2026-12-26"]
    y-axis "stars" 101 --> 104
    line [103, 102, 103, 103]
```

2026-12-19 103 → 2026-12-26 103（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `55b0943173b4` · [字段定义](../../DATASET.md)*
