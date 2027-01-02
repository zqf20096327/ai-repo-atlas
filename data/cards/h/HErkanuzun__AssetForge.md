# HErkanuzun/AssetForge

⭐ 14 · TypeScript · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/HErkanuzun/AssetForge) · [官网](https://github.com/HErkanuzun/AssetForge/releases/latest) · 个人维护

**给独立游戏开发者的 AI 游戏资产生产工作室，产出直接导入 UE5**

面向 Windows 的开源游戏资产生产应用：用户用自然语言描述需求，应用生成生产计划，通过用户选择的外部服务（Meshy、ComfyUI、ElevenLabs 等）或内置工作室生成 3D、贴图、像素画、VFX、音频、音乐、动画与 UI，经质量检查后导入 Unreal Engine 5。机制上每个生成器为可替换连接器，支持托管服务、本地模型或内置工作室互换，按项目记录各工具产出质量评分。当前版本 0.66.2（alpha），约 89% 路程通往 1.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 17 个内置工作室与 27 条现成流水线，覆盖像素画到动画
- 生成器可互换：托管服务、本地模型（Ollama/vLLM/ComfyUI）或 OpenAI 兼容端点
- MCP server/client：Claude Code 等 MCP 客户端可驱动流水线
- 质量检查回路：技术检查加 AI 视觉/音频检查，不达标自动重试

## 适用场景

- 为 Unreal Engine 5 项目批量生成游戏就绪的 3D 模型与贴图
- 用 AI 按已有游戏的设计语言生成配套角色、音效和音乐
- 在应用内制作像素画、UI 主题和自适应游戏音乐
- 通过 Claude Code 等 agent 驱动资产生产流水线

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L15: **AssetForge** is a free, open-source **AI-assisted game production studio for Windows**. Describe what your game n
> L112: |Prompt engine, art direction, vision QA|Claude, or any OpenAI-compatible / local LLM (Ollama, LM Studio, vLLM, Op

## 星数曲线

```mermaid
xychart-beta
    title "HErkanuzun/AssetForge 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-18", "2026-12-30", "2027-01-02"]
    y-axis "stars" 6 --> 15
    line [7, 8, 12, 13, 14, 14]
```

2026-12-04 7 → 2027-01-02 14（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `ea7020bc98b7` · [字段定义](../../DATASET.md)*
