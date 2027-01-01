# lingning0806/Anime_Prompt_Studio

⭐ 3 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/lingning0806/Anime_Prompt_Studio) · 个人维护 · 中文 README

**面向 ComfyUI 用户的本地二次元出图工作台与提示词管理工具**

连接本地 ComfyUI 的可视化创作前端：点选角色、服设、姿势、场景、画风自动拼装 Danbooru 正负提示词并触发出图，提供 Scratch 积木式调配台、双人四站位三层分区遮罩防串衣、四大资产馆与出图画廊元数据回读。可选 AI 助手支持 OpenAI 兼容云端 API 与本地 Ollama，内置纯标准库 MCP Server（15 个工具）供 Claude Desktop/Cursor 等调用。运行需已有 ComfyUI 与 SDXL 系底模；Camie-Tagger、ControlNet、FaceDetailer、Ollama 均为可选，未安装时降级运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Scratch 积木式 Danbooru 提示词拼装，点选生成完整正负词直连出图
- 双人 4 向站位与 ConditioningSetMask 三层分区遮罩，0 额外显存
- 内置 15 工具 MCP Server（纯 Python 标准库，无 SDK 依赖）
- 环境体检与 hf-mirror 镜像断点续传下载模型与节点

## 适用场景

- 不写英文 Tag 也能拼装二次元提示词并出图
- 生成双角色构图并减少发色瞳色服饰互串
- 把角色/服设/姿势/画风沉淀为可复用资产库
- 通过 MCP 让桌面 AI 客户端代为建卡与试跑出图

## 场景标签

`提示工程` `图像生成` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L14: 一套面向 **ComfyUI（SDXL / Illustrious / NoobAI-XL V-Pred / Anima DiT）** 的全本地、**0 显存常驻**二次元创作暗房工作台（支持独立桌面窗口模式）。开箱自动识别本机 
> L53: - **右侧 AI 助手（完全可选）**：支持 0 显存占用的 **OpenAI 兼容云端 API**（Gemini / DeepSeek / 硅基流动 / OpenRouter / OpenAI / LM Studio）与本地离
> L110: |**ComfyUI + 任意 SDXL / NoobAI / IL / Anima 底模**|**必需**|核心渲染与出图引擎|仍可正常打开工作台拼词与管理资产|

## 星数曲线

```mermaid
xychart-beta
    title "lingning0806/Anime_Prompt_Studio 星数(近 2 点)"
    x-axis ["2026-12-27", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6ed23f50b3fc` · [字段定义](../../DATASET.md)*
