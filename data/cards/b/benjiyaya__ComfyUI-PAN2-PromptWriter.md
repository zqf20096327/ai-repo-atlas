# benjiyaya/ComfyUI-PAN2-PromptWriter

⭐ 3 · Python · Apache-2.0 · 推送 2026-11-24 · [GitHub](https://github.com/benjiyaya/ComfyUI-PAN2-PromptWriter) · 个人维护

**为 ComfyUI 用户提供本地 LLM 改写 PAN2 视频结构化提示词的节点**

一个 ComfyUI 自定义节点：把一句粗略场景想法改写为 PAN2 视频模型所需的结构化 JSON 正/负提示词。机制上捆绑 PAN2 官方 rewriter 系统提示词（逐字复制），通过 ComfyUI 原生 Generate Text 路径调用加载为 CLIP 文本编码器的本地 LLM 执行改写，负向提示词按 duration 注入上游固定模板。无 API key、无云端调用、无额外 Python 依赖；安装依赖 ComfyUI v0.45+ 原生文本编码器节点。支持文本生成视频与图像生成视频两种模式，改写输出强制遵守事件时间连续、相机标签固定列表、token 预算等规则。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 捆绑 PAN2 官方 rewriter 策略提示词，本地 LLM 生成符合 schema 的 caption JSON
- 通过 ComfyUI 原生 Generate Text 路径运行本地 LLM，无 API key、无云端调用
- 负向提示词按 duration 自动注入上游固定模板
- I2V 模式读取首帧图像并由视觉 LLM 写入 init_frame_visual_description

## 适用场景

- 在使用 PAN2 出视频前把一句粗略想法改写成合规 caption JSON
- T2V/I2V 流水线中自动生成 duration 感知的正负提示词
- 离线本地环境下完成提示词改写，不走云端 API

## 场景标签

`提示工程` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L3: Rewrite a rough, one-line scene idea into the **structured JSON prompt pair that the PAN2 video model expects** — us
> L5: The PAN 2 video model (ifm-ai/PAN2) does not work well with plain prose prompts. It expects a caption JSON with a fi

## 星数曲线

```mermaid
xychart-beta
    title "benjiyaya/ComfyUI-PAN2-PromptWriter 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-06 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a0995e90eef3` · [字段定义](../../DATASET.md)*
