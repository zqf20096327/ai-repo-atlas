# DemonGatanjieu/Anomalous_Model_Browser

⭐ 282 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/DemonGatanjieu/Anomalous_Model_Browser) · 个人维护 · 中文 README

**给 ComfyUI 用户的本地资产伴侣：管模型、修缺件、可接 AI**

以 ComfyUI 扩展形式安装（零自定义节点），提供模型库管理：拖入 .safetensors/.gguf 文件后读取文件头识别模型类型与底模并归位；按 SHA-256 哈希在 Civitai 匹配封面、触发词与作者设置；通过模型指纹在打开工作流时自动修复移动/改名导致的缺模型节点；支持按提示词、种子等检索 output 图片库并拖回画布恢复工作流。可选功能为 MCP 工作台，允许外部 AI 应用在副本页上操作画布，带隐私模式与撤销记录。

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

- 读取 .safetensors/.gguf 文件头识别 25+ 新架构与模型类型，不执行 pickle 代码
- SHA-256 指纹匹配 Civitai 元数据，并用于一键修复缺模型节点
- output 图片库按提示词/模型哈希检索，拖图回画布恢复完整工作流
- 可选 MCP 工作台与隐私模式，所有变更记录于 Activity 可一键撤销

## 适用场景

- 下载的模型文件不知道该放进哪个目录，拖进去自动归位
- 分享工作流后对方红节点缺模型，按指纹自动匹配或重装
- 按提示词或 LoRA 找到以前出过的图并还原其工作流
- 让外部 MCP AI 应用代为搭建 ComfyUI 节点连线路径

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L4: *A 100% local companion for ComfyUI's everyday chores — zero custom nodes, zero VRAM.*
> L30: - **Zero custom nodes.** The canvas and nodes stay 100% standard ComfyUI (or node packs you already installed), so 
> L64: Want a cloud LLM (Claude, Cursor, Antigravity, or other MCP apps) to help wire, organize, and explore ComfyUI route

## 星数曲线

```mermaid
xychart-beta
    title "DemonGatanjieu/Anomalous_Model_Browser 星数(近 24 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 204 --> 289
    line [211, 212, 215, 217, 218, 220, 228, 235, 236, 238, 241, 245, 249, 254, 260, 265, 266, 271, 272, 274, 275, 279, 282, 282]
```

2026-11-18 211 → 2026-12-17 282（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2d80b01837ee` · [字段定义](../../DATASET.md)*
