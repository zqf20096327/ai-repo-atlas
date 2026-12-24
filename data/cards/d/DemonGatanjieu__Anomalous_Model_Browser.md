# DemonGatanjieu/Anomalous_Model_Browser

⭐ 294 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/DemonGatanjieu/Anomalous_Model_Browser) · 个人维护 · 中文 README

**给 ComfyUI 用户的本地模型资产与工作流管理伴侣**

以 ComfyUI 扩展形式运行的纯本地伴侣工具，零自定义节点、加载时不占显存。功能包括：模型文件导入与分类归位（读取 safetensors/gguf 头部识别类型与基础模型）、按 SHA-256 哈希在 Civitai 匹配封面与触发词、通过模型指纹一键修复工作流缺失模型、按提示词等条件检索输出图库并拖回画布还原工作流。可选接入云 LLM（MCP 协议）作为协作助手，画布旁展示 AI 所做修改并支持一键撤销与隐私模式。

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

- 按 SHA-256 哈希匹配 Civitai，识别 25+ 新架构的离线文件头检测
- 模型指纹机制在工作流打开前自动找回被移动/重命名的模型
- 图库按提示词、checkpoint、LoRA、seed、模型哈希检索，拖图还原工作流
- 可选 MCP AI 协作：改动记录于 Activity 并可一键撤销，支持隐私模式

## 适用场景

- 整理下载目录里散乱的模型文件并自动归入 ComfyUI 对应文件夹
- 打开他人分享的工作流时一键补齐缺失的模型文件
- 在大量出图中按提示词和模型检索并恢复当时的完整工作流
- 让云端 LLM 在隐私可控的前提下协助搭建 ComfyUI 节点图

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L4: *A 100% local companion for ComfyUI's everyday chores — zero custom nodes, zero VRAM.*
> L30: - **Zero custom nodes.** The canvas and nodes stay 100% standard ComfyUI (or node packs you already installed), so 
> L70: Want a cloud LLM (Claude, Cursor, Antigravity, or other MCP apps) to help wire, organize, and explore ComfyUI route

## 星数曲线

```mermaid
xychart-beta
    title "DemonGatanjieu/Anomalous_Model_Browser 星数(近 23 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 222 --> 300
    line [228, 235, 236, 238, 241, 245, 249, 254, 260, 265, 266, 271, 272, 274, 275, 279, 282, 285, 287, 288, 290, 292, 294]
```

2026-11-25 228 → 2026-12-24 294（+66）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `b89282be7866` · [字段定义](../../DATASET.md)*
