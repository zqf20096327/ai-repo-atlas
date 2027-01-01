# GooDAnDReaDY/dsh-image-gen

⭐ 18 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/GooDAnDReaDY/dsh-image-gen) · 个人维护 · 中文 README

**面向 DeepSeek Harness 的图像生成与处理插件套件**

以 DSH 插件形式发布的视觉生成与图像处理套件，通过可插拔 provider（FAL、Replicate、OpenAI、ChatGPT Plus、Grok、ComfyUI、SeaDream、Gemini 等）生成图像，并提供 remove_background、upscale_image、vectorize_image、blend_images 等处理工具，附带风格预设与聊天卡片。机制上包含计费前的 Interactive Approval Gate、provider 快速切换、资产 Vault 与语义检索、回放/溯源清单导出。以 npm 包分发，运行依赖 Node 与 DeepSeek Harness 宿主环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 可插拔多 provider 图像生成（FAL、Replicate、OpenAI、ComfyUI 等）
- 计费前的 Interactive Approval Gate 与零泄漏回滚端点
- remove_background / upscale_image / vectorize_image / blend_images 图像处理工具
- 会话级资产编目、语义命名与 Vault 相似度检索

## 适用场景

- 在 DeepSeek Harness 对话中直接生成与迭代图像
- 为聊天卡片内的图像做背景移除、放大、矢量化处理
- 按会话整理生成资产并做语义/相似度检索

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L39:  Comprehensive Visual Generation & Image Processing Suite for DeepSeek Harness
> L77: * **One-Click In-App Auto-Updater**: Direct 1-click update support inside the plugin Settings Card (`UpdaterSection

## 星数曲线

```mermaid
xychart-beta
    title "GooDAnDReaDY/dsh-image-gen 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-13", "2026-12-18", "2027-01-01"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-12-02 16 → 2027-01-01 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `05a26f535d61` · [字段定义](../../DATASET.md)*
