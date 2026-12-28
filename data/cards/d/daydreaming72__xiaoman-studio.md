# daydreaming72/xiaoman-studio

⭐ 5 · JavaScript · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/daydreaming72/xiaoman-studio) · 个人维护 · 中文 README

**给 ComfyUI 的中文创作界面，本地模型整理提示词出图**

以 ComfyUI 自定义节点形式安装的中文优先界面：用户输入中文描述，由本机 Ollama 运行的 qwen3:4b-instruct 整理成英文提示词，再经 ComfyUI 工作流出图。提供角色/服装/配饰分组锁定、中文-英文标签实时释义、Civitai 与 Hugging Face 的 LoRA 搜索下载、8 GB 显存下语言模型与绘图模型轮换使用、可恢复删除的回收区等功能，并附带文生图、图生图、高清放大等示例工作流。仅支持 Windows，需已装好的 ComfyUI 与 Ollama；接口无登录验证，README 提醒勿暴露公网。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本机 Ollama 运行 qwen3:4b-instruct 把中文描述整理成英文提示词
- 角色、服装、配饰分组锁定，换装不丢角色特征
- LoRA 搜索下载自动带入触发词并提示底模兼容性
- 8 GB 显存下语言模型与绘图模型轮换使用

## 适用场景

- 用中文描述想法直接生成图片
- 统一管理 LoRA 与提示词方案
- 低显存设备上同时使用语言模型与绘图模型

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L3: 给 ComfyUI 用的中文创作界面。用中文描述想法，本地语言模型把它整理成英文提示词，再交给 ComfyUI 出图。
> L11: - **中文整理提示词**：用本机 Ollama 运行 `qwen3:4b-instruct`，新描述与旧标签冲突时以新描述为准

## 星数曲线

```mermaid
xychart-beta
    title "daydreaming72/xiaoman-studio 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-26 4 → 2026-12-28 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9295758be506` · [字段定义](../../DATASET.md)*
