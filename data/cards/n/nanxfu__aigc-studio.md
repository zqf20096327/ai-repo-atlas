# nanxfu/aigc-studio

⭐ 37 · JavaScript · 推送 2026-12-19 · [GitHub](https://github.com/nanxfu/aigc-studio) · [官网](https://aigc-studio-8rj.pages.dev/) · 个人维护 · 中文 README

**面向个人创作者的本地桌面 AIGC 工作台，按需切换云/本机算力**

基于 Electron 的桌面客户端，整合出图、局部改、图生视频、图生 3D 与素材后期（像素对齐、序列帧切片、PBR 拆解、SVG 转换等 8 项工坊算子）。本机 GPU（Vulkan/CUDA）离线推理，重任务可切换 Kaggle/Colab 免费额度、Vast.ai/SaladCloud 按秒租卡、私有 Worker 或商业 API，队列空闲自动停机。作品与参数存本地；内置 MCP Server 暴露 14 个工具供 Cursor/Claude 等调用。Windows 提供安装包与便携版，macOS/Linux 走源码（Node.js ≥24）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 图片/视频/3D 三个创作域原地接力，版本树自动管理
- 内置 MCP Server（14 工具+4 工作流模板），可直接导出到项目目录
- 创作助手接入 DeepSeek、Kimi、通义千问、OpenRouter、Anthropic、本地 Ollama 等 12 家模型服务
- 云卡护栏：账单预览、空闲自动停机、退出前核验清零实例

## 适用场景

- 为独立游戏批量生成并整理像素画、序列帧、PBR 材质等素材
- 没有独显时用 Kaggle/Colab 免费额度试玩开源生图模型
- 通过 MCP 让 Cursor/Claude 直接为项目目录生成配图
- 从生图到转视频/3D 再到后期交付的完整流水线工作

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: **装在自己电脑上的个人 AIGC 创作工作台——作品、素材库与后期留在本地，算力按任务插拔。**
> L8: 免配 Python、PyTorch 或 ComfyUI，安装包打开即用。轻任务直接跑本机显卡，重任务按需借云卡或 API，用完自动关机；从找灵感、出图、局部改、转视频/3D 到后期交付，全部收在同一个本地工作区里。
> L54: - **视频（Shot Studio）**：把满意的图直接当首帧或首尾帧，调用 Wan 2.2 I2V A14B（支持双专家 LoRA 与 8+4 动作均衡档）、Wan 2.2 Rapid AIO、LTX-2.5（原生 48kHz

## 星数曲线

```mermaid
xychart-beta
    title "nanxfu/aigc-studio 星数(近 10 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-21"]
    y-axis "stars" 24 --> 38
    line [25, 26, 27, 29, 30, 31, 35, 36, 37, 37]
```

2026-11-29 25 → 2026-12-21 37（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `bc6c262389eb` · [字段定义](../../DATASET.md)*
