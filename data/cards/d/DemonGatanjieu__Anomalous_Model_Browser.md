# DemonGatanjieu/Anomalous_Model_Browser

⭐ 290 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/DemonGatanjieu/Anomalous_Model_Browser) · 个人维护 · 中文 README

**ComfyUI 本地伴侣：模型资产管理、哈希修缺与可追溯 MCP 工作台**

零自定义节点、零显存占用的 ComfyUI 本地伴侣插件。核心功能：拖入 .safetensors/.gguf 等模型文件并自动识别类型与基底模型、按 SHA-256 哈希在 Civitai 匹配真实标题与封面、工作流打开时按指纹自动修复缺失模型、按提示词等条件检索 output 图库并将图片拖回画布还原完整工作流。可选的 MCP AI 协作功能允许 Claude、Cursor 等 MCP 应用以纯语言对话操作画布节点，支持隐私模式与一键撤销。通过 ComfyUI Manager 或 git clone 安装。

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

- 拖入模型文件自动识别类型（Checkpoint/LoRA/VAE/ControlNet 等 25+ 新架构）
- SHA-256 指纹匹配 Civitai 元数据，打开工作流时自动修复缺失模型
- 图库按提示词/模型/种子检索，拖图回画布还原工作流
- 可选 MCP 工作台：Claude/Cursor 等 AI 旁路协作节点搭建，带隐私模式

## 适用场景

- 下载的模型文件不知道该放进哪个文件夹时归类
- 移动/重命名模型目录后修复工作流里的红色缺失节点
- 检索自己生成过的图片并还原其工作流参数
- 让云 LLM 以对话方式辅助搭建 ComfyUI 节点图

## 场景标签

 · 领域:AI 绘图工具/资产管理

## 证据(README 行号)

> L4: *A 100% local companion for ComfyUI's everyday chores — zero custom nodes, zero VRAM.*
> L28: **Not another WebUI, not a replacement for ComfyUI — just ComfyUI made easier to use.**
> L70: Want a cloud LLM (Claude, Cursor, Antigravity, or other MCP apps) to help wire, organize, and explore ComfyUI route

## 星数曲线

```mermaid
xychart-beta
    title "DemonGatanjieu/Anomalous_Model_Browser 星数(近 22 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 213 --> 297
    line [220, 228, 235, 236, 238, 241, 245, 249, 254, 260, 265, 266, 271, 272, 274, 275, 279, 282, 285, 287, 288, 290]
```

2026-11-23 220 → 2026-12-22 290（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b6e036553b2a` · [字段定义](../../DATASET.md)*
