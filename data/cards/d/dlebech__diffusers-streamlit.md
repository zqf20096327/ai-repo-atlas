# dlebech/diffusers-streamlit

⭐ 27 · Python · MIT-0 · 推送 2026-12-03 · [GitHub](https://github.com/dlebech/diffusers-streamlit) · 个人维护

**本地运行开源文生图模型的 Streamlit 界面与 MCP 服务器**

基于 Hugging Face diffusers 的最小化图像生成应用：通过 Streamlit 界面以 Z-Image Turbo、FLUX.2 [klein] 4B、SDXL 等模型进行文生图、图生图与局部重绘，按模型预设 steps/guidance/尺寸参数，支持 CPU offload 自动降显存占用，输出图连带 txt 参数记录存入 outputs/。另提供 mcp_server.py 作为长驻 HTTP MCP 服务器，暴露 list_models/generate_image/edit_image/inpaint 工具供 AI agent 调用同一套模型与调优；仅监听 localhost、无鉴权、单模型驻留内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT-0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- txt2img/img2img/inpaint 三种模式，支持 5 个模型 slug
- 自动 CPU offload：<24GB GPU 降峰值显存（Z-Image 约 12GB、FLUX.2 约 8GB）
- MCP 服务器暴露 3 个生成/编辑工具，模型跨会话驻留
- 每张图自动保存参数 txt，seed 可复现结果

## 适用场景

- 本地 GPU 上体验 Z-Image Turbo 与 SDXL 的文生图
- 让 Claude Code 等 agent 通过 MCP 生成和编辑图像
- 按 seed 与参数记录复现历史生成结果

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: A *super minimal* Streamlit app for playing around with open image generation models: Z-Image Turbo, FLUX.2 [klein] 
> L6: - Text to image (txt2img): Z-Image Turbo, FLUX.2 [klein] 4B, XL 1.0, SDXL Turbo
> L82: `mcp_server.py` is a Model Context Protocol server, so AI agents (Claude Code and others) can generate and edit ima

## 星数曲线

```mermaid
xychart-beta
    title "dlebech/diffusers-streamlit 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-11-20 27 → 2026-12-19 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `59c402091ab6` · [字段定义](../../DATASET.md)*
