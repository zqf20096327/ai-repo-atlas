# dianfangsihuo/ComfyUI-WebUI-Prompt-Bridge

⭐ 61 · JavaScript · MIT · 推送 2026-11-09 · [GitHub](https://github.com/dianfangsihuo/ComfyUI-WebUI-Prompt-Bridge) · [官网](https://github.com/dianfangsihuo/ComfyUI-WebUI-Prompt-Bridge) · 个人维护 · 中文 README

**给 ComfyUI 用户的 WebUI 式提示词编辑工作台**

一个 ComfyUI 自定义节点，把 WebUI 的提示词编辑体验搬进 ComfyUI：中文自动翻译成英文提示词、Danbooru Tag 自动补全与标签块编辑、收藏与历史、负面词管理、LoRA 标签解析与真实加载（缺失时报错）、LoRA/LyCORIS 卡片浏览、模型快速切换、区域提示词控制与生成参数接管。可一键接入本机 AUTOMATIC1111 WebUI 目录复用 styles.csv、Prompt All in One、TagComplete 数据；无本机 WebUI 时使用内置词库离线运行。通过 ComfyUI-Manager、Git URL 或手动克隆安装，仓库不含任何模型文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 中文自动翻译为英文提示词，内置完整 Danbooru 主 Tag 数据与中文解释，可离线使用
- 解析 <lora:name:weight> 标签并调用 ComfyUI 的 LoRA 加载链路，缺失时停止生成并报错
- 一键接入本机 WebUI 目录，复用 styles.csv、Prompt All in One、TagComplete 数据
- 内置区域提示词控制、生成参数接管与生成前检查（空参数、Prompt/Negative 放反等）

## 适用场景

- 在 ComfyUI 里用中文写提示词并自动翻译成英文 Tag
- 批量管理和分类收藏常用角色、服装、画风提示词
- 排查提示词里写了 LoRA 但模型实际未加载的问题
- 复用已有 WebUI 的样式、词库和翻译配置到 ComfyUI 工作流

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L7: **ComfyUI WebUI Prompt Bridge** 是一个给 ComfyUI 使用的 WebUI 式提示词工作台。它把 WebUI 里顺手的提示词输入、Tag 编辑、中文翻译、自动补全、收藏、负面词管理、LoRA 浏览/
> L14: 这个节点就是把两边的优点合到一起：**ComfyUI 负责工作流，WebUI Prompt Bridge 负责提示词、LoRA、区域控制和常用生成助手**。

## 星数曲线

```mermaid
xychart-beta
    title "dianfangsihuo/ComfyUI-WebUI-Prompt-Bridge 星数(近 8 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-30", "2026-12-03", "2026-12-04"]
    y-axis "stars" 52 --> 62
    line [55, 53, 57, 58, 59, 60, 61, 61]
```

2026-11-01 55 → 2026-12-04 61（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `771173229eb6` · [字段定义](../../DATASET.md)*
