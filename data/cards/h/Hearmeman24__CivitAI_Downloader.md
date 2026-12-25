# Hearmeman24/CivitAI_Downloader

⭐ 17 · Python · 推送 2026-12-08 · [GitHub](https://github.com/Hearmeman24/CivitAI_Downloader) · 个人维护

**CivitAI 模型文件下载 CLI：按 ID/URL 下载 LoRA 并校验**

本地命令行下载器，面向需要从 CivitAI 获取模型文件的 Stable Diffusion/ComfyUI 用户。支持模型 ID、版本 ID、AIR 字符串与页面/下载 URL 多种输入形式，用 aria2 断点续传，校验 SHA-256 与文件大小后原子重命名落盘。附带 lora_manager.py 网页界面，可在 GPU pod 上粘贴链接下载 LoRA、浏览已有 LoRA 并按哈希反查 CivitAI 元数据。依赖 Python 3.10+ 与 aria2，需要 CIVITAI_TOKEN 环境变量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持模型 ID、版本 ID、AIR 字符串、页面/下载 URL 多种标识解析
- SHA-256 与精确大小校验，校验通过后原子提升为最终文件名
- aria2 断点续传与 .part 暂存文件恢复
- lora_manager.py 网页可按哈希在 CivitAI 反查 LoRA 名称/触发词/预览图

## 适用场景

- 为 ComfyUI 目录按模型 ID 或 AIR 精确下载 LoRA
- 在 pod 上通过网页粘贴链接下载模型文件
- 校验已下载模型文件的 SHA-256 是否与 CivitAI 发布值一致

## 场景标签

 · 领域:AI 模型资产获取工具

## 证据(README 行号)

> L3: A local command-line downloader for CivitAI LoRAs, checkpoints, embeddings, and
> L10: - Model IDs, model-version IDs, AIR strings, model-page URLs, and download URLs

## 星数曲线

```mermaid
xychart-beta
    title "Hearmeman24/CivitAI_Downloader 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-25"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-21 16 → 2026-12-25 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e4ce153634c2` · [字段定义](../../DATASET.md)*
