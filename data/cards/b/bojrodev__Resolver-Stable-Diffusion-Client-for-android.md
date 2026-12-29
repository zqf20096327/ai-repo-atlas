# bojrodev/Resolver-Stable-Diffusion-Client-for-android

⭐ 17 · JavaScript · GPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/bojrodev/Resolver-Stable-Diffusion-Client-for-android) · [官网](https://bojrodev.github.io/Resolver-Stable-Diffusion-Client-for-android/) · 个人维护

**Android 端 Stable Diffusion 客户端：连 Forge Neo/ComfyUI 生图**

开源的 Android 应用，作为 Stable Diffusion WebUI Forge Neo 与 ComfyUI 的远程客户端：模型在 PC 或托管 GPU 上运行，手机端提供提示词与采样参数编辑、批量队列（同 seed 最多 12 组对比）、工作流 JSON 导入与节点编辑、局部重绘/img2img/放大、按提示词检索的历史库、图片元数据读取与复用，以及 ControlNet/ADetailer 等扩展设置。支持局域网连接与 Cloudflare Tunnel/ngrok 远程接入，APK 分发，要求 Android 10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同时接入 Forge Neo 与 ComfyUI，支持工作流 JSON/API 导出导入与节点输入编辑
- 批量队列最多 12 组设置同 seed 并排对比，后台模式经系统通知查看进度
- 局部重绘画笔、img2img、放大与从图片读取生成参数一键复用
- Magic Prompt 可接 LM Studio/Ollama 本地 LLM 或 OpenAI/Gemini/Claude/OpenRouter API

## 适用场景

- 在手机上远程操控 PC 的 ComfyUI 工作流并排队生图
- 躺床上改提示词跑批量出图，锁屏后靠通知看进度
- 用手机给生成图涂 mask 做局部重绘
- 从历史图按提示词/模型/日期检索并复用参数

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L11: [Resolver][docs] is a free, open-source Android client for **Stable Diffusion WebUI Forge Neo** and **ComfyUI**. Yo
> L11: [Resolver][docs] is a free, open-source Android client for **Stable Diffusion WebUI Forge Neo** and **ComfyUI**. Yo

## 星数曲线

```mermaid
xychart-beta
    title "bojrodev/Resolver-Stable-Diffusion-Client-for-android 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-22", "2026-12-29"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-11-30 16 → 2026-12-29 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `70ab59e89016` · [字段定义](../../DATASET.md)*
