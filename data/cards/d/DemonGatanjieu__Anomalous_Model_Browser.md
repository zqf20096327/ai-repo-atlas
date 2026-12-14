# DemonGatanjieu/Anomalous_Model_Browser

⭐ 275 · JavaScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/DemonGatanjieu/Anomalous_Model_Browser) · 个人维护 · 中文 README

**ComfyUI 零自定义节点的本地模型与工作流资产管理器**

以 ComfyUI 扩展形式运行的本地伴侣工具，不改动画布与节点结构：拖入 .safetensors/.gguf 等模型文件后读取文件头识别类型与基础模型并归位目录，按 SHA-256 哈希在 Civitai 匹配封面、触发词与作者示例参数；打开工作流时按指纹自动修复缺失模型；支持按提示词、模型、种子等检索输出图并拖回画布还原工作流；提供画布存档、预设对比与批处理。另含可选的 MCP AI 工作台与隐私模式，全部变更记录于 Activity 并可一键撤销。通过 ComfyUI Manager 或 git clone 安装。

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

- 读取 .safetensors/.gguf 文件头识别 25+ 新架构并自动归类移动模型文件
- SHA-256 指纹一键修复工作流缺失模型，下载后哈希校验
- 画布存档槽与锁定种子的并排对比运行
- 可选 MCP AI 副驾驶与隐私模式，变更全部可撤销

## 适用场景

- 把下载目录里文件名混乱的模型批量整理到 ComfyUI 正确目录
- 分享或接收工作流图时按指纹自动补回缺失模型
- 按提示词或模型哈希检索历史出图并还原工作流
- 在画布上保存多个版本并排对比参数效果

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L4: *A 100% local companion for ComfyUI's everyday chores — zero custom nodes, zero VRAM.*
> L30: - **Zero custom nodes.** The canvas and nodes stay 100% standard ComfyUI (or node packs you already installed), so 
> L62: Want a cloud LLM (Claude, Cursor, Antigravity, or other MCP apps) to help wire, organize, and explore ComfyUI route

## 星数曲线

```mermaid
xychart-beta
    title "DemonGatanjieu/Anomalous_Model_Browser 星数(近 24 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 198 --> 282
    line [205, 208, 211, 212, 215, 217, 218, 220, 228, 235, 236, 238, 241, 245, 249, 254, 260, 265, 266, 271, 272, 274, 275, 275]
```

2026-11-15 205 → 2026-12-14 275（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `00612fb8264f` · [字段定义](../../DATASET.md)*
