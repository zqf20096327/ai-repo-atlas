# DemonGatanjieu/Anomalous_Model_Browser

⭐ 245 · JavaScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/DemonGatanjieu/Anomalous_Model_Browser) · 个人维护 · 中文 README

**ComfyUI 本地资产管家：模型整理、哈希修缺、AI 工作台**

作为 ComfyUI 的纯本地扩展运行，无需自定义节点、不占显存。核心机制：按 SHA-256 文件哈希在 Civitai 匹配模型元数据与封面；读取 .safetensors/.gguf 文件头识别模型类型与 25+ 架构（不执行 pickle 代码）；工作流缺模型时按指纹一键恢复或从 Civitai 下载校验。另提供画布存档、批量任务、提示词标签编辑。可选通过 MCP 让 Claude 等 AI 在副本标签页上操作 ComfyUI，每步可撤销，并有隐私模式限制本地数据外传。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SHA-256 指纹匹配 Civitai，修复移动/重命名导致的缺模型节点
- 离线读取 .safetensors/.gguf 文件头识别模型类型与 25+ 新架构
- AI Workbench 在副本画布操作，全程留痕、一键 Undo、支持隐私模式
- 画布存档、批量任务单、LoRA 链一键接线与提示词标签编辑

## 适用场景

- 整理下载目录里散落的 safetensors 模型并自动归位
- 打开别人的工作流时快速补齐缺失的 checkpoint/LoRA
- 按提示词、seed、模型哈希搜索历史出图并还原工作流
- 让 Claude/Cursor 通过 MCP 帮忙搭 ComfyUI 工作流

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L4: *A 100% local companion for ComfyUI's everyday chores — zero custom nodes, zero VRAM.*
> L26: - **Zero custom nodes.** The canvas and nodes stay 100% standard ComfyUI (or node packs you already installed), so 
> L116:  🤖 Optional: AI Workbench & Privacy Controls (MCP — works on a copy, every step undoable)

## 星数曲线

```mermaid
xychart-beta
    title "DemonGatanjieu/Anomalous_Model_Browser 星数(近 27 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 119 --> 256
    line [138, 142, 145, 149, 151, 154, 130, 191, 195, 198, 199, 200, 204, 205, 208, 211, 212, 215, 217, 218, 220, 228, 235, 236, 238, 241, 245]
```

2026-10-28 138 → 2026-11-30 245（+107）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b9f06e328da5` · [字段定义](../../DATASET.md)*
