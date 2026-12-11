# DemonGatanjieu/Anomalous_Model_Browser

⭐ 272 · JavaScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/DemonGatanjieu/Anomalous_Model_Browser) · 个人维护 · 中文 README

**ComfyUI 的零自定义节点本地伴侣：管理模型资产并修复缺模型**

作为 ComfyUI 的本地配套工具运行：拖入 .safetensors/.gguf 等模型文件并按类型归档，通过 SHA-256 哈希在 Civitai 匹配封面、触发词与作者示例参数；打开工作流时按指纹自动补回被移动或重命名的模型，缺失模型可按指纹从 Civitai 下载并校验。提供画廊检索（按提示词/checkpoint/LoRA/seed 等）与画布存档对比。可选 MCP 工作台让云端 LLM 在画布旁辅助搭建节点，带隐私模式与一键撤销。通过 ComfyUI Manager 或 git clone 安装，本体不占显存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SHA-256 指纹匹配：打开工作流时自动补回移动/重命名的模型
- 读取 .safetensors/.gguf 头部识别模型类型与底模（不执行 pickle 代码）
- 离线头部识别支持 25+ 新架构（Flux/Qwen/Z-Image 等）
- 可选 MCP AI 协作：操作在副本页进行、每步可撤销、隐私模式严格本地

## 适用场景

- 下载的模型不知道放哪个目录，拖进来自动归类
- 共享的工作流缺模型，按指纹一键找回或重装
- 按提示词/模型/种子搜索自己的输出图并拖回画布还原工作流

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L30: - **Zero custom nodes.** The canvas and nodes stay 100% standard ComfyUI (or node packs you already installed), so 
> L62: Want a cloud LLM (Claude, Cursor, Antigravity, or other MCP apps) to help wire, organize, and explore ComfyUI route
> L68: 1. In **ComfyUI Manager**, search `Anomalous Model Browser`, install it and restart ComfyUI. Or clone it into `cust

## 星数曲线

```mermaid
xychart-beta
    title "DemonGatanjieu/Anomalous_Model_Browser 星数(近 25 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 192 --> 279
    line [199, 200, 204, 205, 208, 211, 212, 215, 217, 218, 220, 228, 235, 236, 238, 241, 245, 249, 254, 260, 265, 266, 271, 272, 272]
```

2026-11-12 199 → 2026-12-11 272（+73）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `ff2c36a89227` · [字段定义](../../DATASET.md)*
