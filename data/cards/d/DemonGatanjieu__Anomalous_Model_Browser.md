# DemonGatanjieu/Anomalous_Model_Browser

⭐ 275 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/DemonGatanjieu/Anomalous_Model_Browser) · 个人维护 · 中文 README

**ComfyUI 零自定义节点本地伴侣：管理模型资产并修复缺失模型**

以 ComfyUI 扩展形式安装的纯本地伴侣工具，不添加自定义节点、不占用显存。核心功能：按 SHA-256 哈希在 Civitai 匹配本地模型，补全封面、触发词与作者参数；通过模型指纹自动找回被移动或重命名的模型，缺失模型可按指纹从 Civitai 下载并哈希校验；图库按提示词/种子/模型哈希检索并可拖拽恢复工作流；画布存档可并排对比与批量运行。可选 MCP 工作台允许外部 AI 应用操作画布，支持隐私模式与一键撤销。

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

- SHA-256 指纹匹配 Civitai 元数据，一键修复缺失/被移动的模型
- 读取 .safetensors/.gguf 文件头识别 25+ 架构，不执行 pickle 代码
- 输出图库检索并可拖拽图片恢复完整工作流
- MCP 工作台支持外部 AI 操作画布，带隐私模式与撤销日志

## 适用场景

- 整理满盘匿名命名的模型文件并补全触发词与封面
- 打开他人工作流时自动找回缺失模型
- 按提示词和种子找回旧图的生成参数
- 画布上多版本参数并排对比出图

## 场景标签

 · 领域:AI 绘图工具链/资产管理

## 证据(README 行号)

> L4: *A 100% local companion for ComfyUI's everyday chores — zero custom nodes, zero VRAM.*
> L30: - **Zero custom nodes.** The canvas and nodes stay 100% standard ComfyUI (or node packs you already installed), so 
> L62: Want a cloud LLM (Claude, Cursor, Antigravity, or other MCP apps) to help wire, organize, and explore ComfyUI route

## 星数曲线

```mermaid
xychart-beta
    title "DemonGatanjieu/Anomalous_Model_Browser 星数(近 24 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13"]
    y-axis "stars" 197 --> 282
    line [204, 205, 208, 211, 212, 215, 217, 218, 220, 228, 235, 236, 238, 241, 245, 249, 254, 260, 265, 266, 271, 272, 274, 275]
```

2026-11-14 204 → 2026-12-13 275（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `ba3d5eb5e607` · [字段定义](../../DATASET.md)*
