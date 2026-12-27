# wangjue520/wwy-launcher

⭐ 124 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/wangjue520/wwy-launcher) · 个人维护 · 中文 README

**给不懂 Python 的用户一键部署和启动 ComfyUI/Forge 的启动器**

Windows 桌面启动器，管理 ComfyUI 与 Forge WebUI（Neo/Classic）两种后端：自动下载便携 Python/Git 完成部署，支持多实例同时运行与共享模型库；提供 Civitai/哩布哩布/HF/魔搭模型下载（断点续传+SHA256 校验）、输出图管理、WD14 打标、LoRA 训练器部署、插件版本管理与图片生成参数读取。界面四种语言。要求 Windows 10 1803+/11，NVIDIA 显卡体验较好，预留约 25GB 磁盘；解压后双击 bat 运行，无需预装环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零环境要求：自动下载便携 Python 3.13 + Git，双击 bat 全自动引导
- 多实例同时运行，所有实例共享一份模型库，合并按内容去重
- Civitai/HF/魔搭测速选线下载模型，断点续传 + SHA256 校验
- WD14 反推打标与 LoRA 训练器（sd-scripts/musubi-tuner）一键部署

## 适用场景

- 不懂 Python 也想在本机跑 ComfyUI 或 Forge 出图
- 一台机器管理多个 WebUI/ComfyUI 实例并共用模型
- 下载 Civitai/哩布哩布模型并自动分类整理 LoRA
- 给 SDXL 等底模训练 LoRA 并批量打标图片

## 场景标签

`图像生成` `微调` · 领域:内容生成

## 证据(README 行号)

> L7: 面向不懂 Python 的用户：界面美观、开箱即用、出错有提示（界面支持简体中文 / English / 日本語 / 繁體中文，第一次打开跟随系统语言）。
> L24: - **一个启动器管两种后端**：ComfyUI 和 Forge WebUI 都支持，自动识别安装类型
> L27: - **一键部署**：Forge Neo（推荐）/ Classic / ComfyUI，便携 Python + Git + 源码 + torch 预下载全自动

## 星数曲线

```mermaid
xychart-beta
    title "wangjue520/wwy-launcher 星数(近 5 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 112 --> 125
    line [113, 114, 116, 119, 124]
```

2026-12-23 113 → 2026-12-27 124（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `27dcae781bef` · [字段定义](../../DATASET.md)*
