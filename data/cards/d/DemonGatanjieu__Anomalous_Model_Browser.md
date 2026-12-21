# DemonGatanjieu/Anomalous_Model_Browser

⭐ 288 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/DemonGatanjieu/Anomalous_Model_Browser) · 个人维护 · 中文 README

**ComfyUI 零自定义节点本地伴侣：管理模型资产与修复缺模型**

以 ComfyUI 自定义节点形式安装的本地伴侣工具，不加载模型、不占显存。核心功能：拖入/导入 safetensors、gguf 等模型文件并自动识别类型与基础模型归位；按 SHA-256 哈希在 Civitai 匹配封面、触发词与作者示例参数；通过模型指纹在打开工作流时自动恢复被移动或重命名的模型缺失节点；按提示词、LoRA、种子等检索本地图库并把图片拖回画布还原工作流。另提供可选 MCP 工作台，让 Claude、Cursor 等 MCP 应用调用内建工具块操作画布，带隐私模式与撤销记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 SHA-256 指纹一键修复工作流中的缺失模型节点，支持撤销
- 扫描 Civitai 匹配封面、触发词、基础模型徽章与多版本合并卡片
- 离线读取文件头识别 25+ 新架构，不执行 pickle 格式代码
- 可选 AI 协作面板：MCP 应用调用内建工具块，带隐私模式与一键撤销

## 适用场景

- 把下载到桌面/下载目录的模型文件自动归位到正确文件夹
- 共享工作流时让对方按指纹精确匹配或重装模型
- 按提示词、模型哈希等检索输出图并拖回画布复现工作流
- 让外部 MCP AI 应用协助接线与整理 ComfyUI 路由

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L30: - **Zero custom nodes.** The canvas and nodes stay 100% standard ComfyUI (or node packs you already installed), so 
> L70: Want a cloud LLM (Claude, Cursor, Antigravity, or other MCP apps) to help wire, organize, and explore ComfyUI route
> L76: 1. In **ComfyUI Manager**, search `Anomalous Model Browser`, install it and restart ComfyUI. Or clone it into `cust

## 星数曲线

```mermaid
xychart-beta
    title "DemonGatanjieu/Anomalous_Model_Browser 星数(近 22 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 211 --> 295
    line [218, 220, 228, 235, 236, 238, 241, 245, 249, 254, 260, 265, 266, 271, 272, 274, 275, 279, 282, 285, 287, 288]
```

2026-11-22 218 → 2026-12-21 288（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `b47a90a2d81e` · [字段定义](../../DATASET.md)*
