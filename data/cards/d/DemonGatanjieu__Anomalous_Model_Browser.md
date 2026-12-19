# DemonGatanjieu/Anomalous_Model_Browser

⭐ 287 · JavaScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/DemonGatanjieu/Anomalous_Model_Browser) · 个人维护 · 中文 README

**给 ComfyUI 用户的零自定义节点本地资产管理与修缺工具**

以 ComfyUI 扩展形式运行的本地伴侣工具，不加载 AI 模型、不占显存。功能覆盖：拖入模型文件自动识别类型并归位目录、按 SHA-256 哈希在 Civitai 匹配封面/触发词/基础模型、打开工作流时按指纹一键补回缺失模型、图库按提示词/模型/种子检索并可拖图回工作流、画布存档与姿势骨架库。可选接入云 LLM（MCP 协议）作为画布旁的 AI 协作助手，支持隐私模式将提示词与图片保持本地。安装经由 ComfyUI Manager 或 git clone 至 custom_nodes。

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
- 按 SHA-256 指纹在工作流打开时自动恢复缺失模型，可哈希校验从 Civitai 下载
- 全部变更记录在 Activity 并支持一键 Undo，日常浏览可离线
- 可选 MCP AI 协作助手：节点在画布高亮、默认在副本标签页操作、隐私模式保持本地

## 适用场景

- 下载的模型文件自动归入正确的 ComfyUI 目录
- 分享工作流后接收方按指纹找回或重装缺失模型
- 按提示词和参数检索历史出图并拖回画布复现
- 让云端 LLM 辅助搭建 ComfyUI 节点图而不上传本地信息

## 场景标签

 · 领域:AI绘图工具链/资产管理

## 证据(README 行号)

> L4: *A 100% local companion for ComfyUI's everyday chores — zero custom nodes, zero VRAM.*
> L72: **Zero VRAM, light on your computer**: the plugin itself loads no AI models and takes **zero VRAM** away from image

## 星数曲线

```mermaid
xychart-beta
    title "DemonGatanjieu/Anomalous_Model_Browser 星数(近 22 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-19"]
    y-axis "stars" 208 --> 292
    line [215, 217, 218, 220, 228, 235, 236, 238, 241, 245, 249, 254, 260, 265, 266, 271, 272, 274, 275, 279, 282, 285]
```

2026-11-20 215 → 2026-12-19 285（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fbb1783dda6e` · [字段定义](../../DATASET.md)*
