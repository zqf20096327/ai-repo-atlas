# bojrodev/Resolver-Stable-Diffusion-Client-for-android

⭐ 18 · JavaScript · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/bojrodev/Resolver-Stable-Diffusion-Client-for-android) · [官网](https://bojrodev.github.io/Resolver-Stable-Diffusion-Client-for-android/) · 个人维护

**手机端控制 Forge Neo/ComfyUI 出图的 Android 客户端**

开源 Android 客户端，连接 PC 或托管 GPU 上运行的 Stable Diffusion WebUI Forge Neo 与 ComfyUI，在手机上完成生成、排队、inpaint、img2img、放大、工作流导入与编辑、模型/图片历史管理等操作。支持后台生成与 Android 通知查看进度、同 seed 12 组参数对比、从图片读取生成参数复用。模型在 PC 端运行，手机不承担推理；连接方式分本地局域网与 Cloudflare Tunnel/ngrok 远程两种，需 Android 10+。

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

- 同时支持 Forge Neo 与 ComfyUI 双后端，可导入标准 workflow JSON/API 导出
- inpaint 画笔、img2img、放大、12 组同 seed 参数对比
- 后台模式：锁屏后通过 Android 通知查看生成进度
- Magic Prompt 可接 LM Studio/Ollama 或 API 扩写提示词

## 适用场景

- 不想守在电脑前，在手机上排队和微调出图
- 用画笔在手机上修补生成图的局部
- 导入 ComfyUI 工作流并在手机上调整节点参数
- 通过 Bridge 从 Civitai/Hugging Face 直接下载模型到 PC

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L11: [Resolver][docs] is a free, open-source Android client for **Stable Diffusion WebUI Forge Neo** and **ComfyUI**. Yo
> L52: - **[Forge Neo][forge]** — Keep separate checkpoints, prompts and settings for SDXL, Anima, Qwen/Z-Image, Flux and 
> L156: You can generate images with Forge Neo or ComfyUI alone.

## 星数曲线

```mermaid
xychart-beta
    title "bojrodev/Resolver-Stable-Diffusion-Client-for-android 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-22", "2026-12-31", "2027-01-02"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-12-03 16 → 2027-01-02 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0c9319066c2b` · [字段定义](../../DATASET.md)*
