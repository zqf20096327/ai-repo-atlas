# cyberdeliaAI/CyberHub

⭐ 20 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/cyberdeliaAI/CyberHub) · 组织维护

**本地优先的 AI 图库工作台：管理 SD/ComfyUI 图片与提示词**

运行在本机的 AI 图片集合工作区，可索引大规模图库、读取生成元数据（Automatic1111/Forge、ComfyUI、Civitai、InvokeAI、NovelAI、SwarmUI、Fooocus、Easy Diffusion 等格式）、检索提示词与模型。采用模块化结构：基础包含 Core、Settings、Module Manager 与 Gallery，其余稳定/测试模块可单独安装更新。AI 功能包括本地视觉模型自动打标、本地视觉语言模型生成 LoRA 训练字幕；可通过 OpenAI 兼容接口连接 LM Studio 等本地服务器。图片不上传云端，支持 Docker 与访问令牌认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模块化管理：Core/Gallery 及 16 个官方模块独立安装与更新
- 读取多种生成工具的元数据（A1111/Forge、ComfyUI、Civitai、NovelAI 等 8 类）
- 本地模型自动打标与 LoRA 训练字幕生成
- OpenAI 兼容中央 AI 连接，支持 LM Studio/oMLX 与 API key

## 适用场景

- 本地整理和检索大量 Stable Diffusion 生成图片
- 为 LoRA 训练批量生成图片字幕
- 按元数据过滤对比四张图的生成参数
- 局域网内多设备访问本地图库

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: **A local workspace for AI image collections, metadata, prompting and image tools.**
> L37: - **Auto Tagger**: create local visual AI tags for Gallery images and search by
> L111: Use **Settings → AI connection** to configure an OpenAI-compatible server such

## 星数曲线

```mermaid
xychart-beta
    title "cyberdeliaAI/CyberHub 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-12-31 20 → 2027-01-02 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e9e15a05a0af` · [字段定义](../../DATASET.md)*
