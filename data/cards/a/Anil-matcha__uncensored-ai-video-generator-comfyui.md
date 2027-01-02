# Anil-matcha/uncensored-ai-video-generator-comfyui

⭐ 12 · MIT · 推送 2026-12-18 · [GitHub](https://github.com/Anil-matcha/uncensored-ai-video-generator-comfyui) · [官网](https://muapi.ai/ai-spicy-video-generator) · 组织维护

**无 GPU 笔记本跑 Spicy 视频模型的 ComfyUI 节点指南**

一个以图文指南为主体的仓库，讲解在 ComfyUI 中通过 Muapi 节点运行 Seedance、Wan、MiniMax H3 等「Spicy」视频模型：本地仅运行 ComfyUI，生成请求发送到 Muapi 服务器执行，产出视频回传到本地输出目录，因此不需要本地 GPU。节点代码托管在配套仓库 SamurAIGPT/muapi-comfyui，本仓库给出克隆安装、配置 API key、加载工作流与参数设置的步骤，并列出各模型端点与分辨率。生成按量付费，需 Muapi API key 与网络连接；Seedance 3.0 API 部分标注为 coming soon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- ComfyUI 本地运行、模型在服务端执行，无本地 GPU 也可生成视频
- 列出 Seedance/Wan/MiniMax H3 等 Spicy 模型的端点名与分辨率对照表
- 提供文本生成视频与图片生成视频两类节点及示例工作流 JSON
- 模型专用参数通过 extra_params_json 以 JSON 传入

## 适用场景

- 在没有显卡的笔记本上通过 ComfyUI 调用云端模型生成视频
- 需要较低内容过滤等级的 Spicy 端点做图生视频/文生视频
- 按 Muapi 端点表挑选分辨率与模型组合工作流

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: ComfyUI is a free app where you build AI workflows by connecting boxes (called nodes) with wires. Normally video mod
> L13: **This repo:** ComfyUI nodes for running spicy video models such as Seedance without a local GPU.

## 星数曲线

```mermaid
xychart-beta
    title "Anil-matcha/uncensored-ai-video-generator-comfyui 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-10", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 12, 12]
```

2026-12-03 10 → 2027-01-02 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `fdbf5f75d129` · [字段定义](../../DATASET.md)*
