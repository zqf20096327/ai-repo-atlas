# jordenyt/stable_diffusion_sketch

⭐ 131 · Java · GPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/jordenyt/stable_diffusion_sketch) · 个人维护

**Android 平板/手机上的绘图转 AI 图像客户端，连接自建 ComfyUI**

一款 Android 客户端应用：用户在画布上手绘草图，应用通过 ComfyUI Restful API Gateway（ComfyuiGW）调用已发布的 ComfyUI 工作流，支持 txt2img、img2img、inpainting、参考图生成、放大与视频等模式，以及由网关工作流驱动的 prompt 扩写/改写。应用本身不内嵌任何 Stable Diffusion 后端，仅向网关提交任务并轮询结果；参数可按 Workflow/Server/App/Override/Runtime 五级配置。提供 APK 下载，也可从源码构建；依赖服务器上运行的 ComfyUI 与 ComfyuiGW。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 ComfyuiGW 网关调用已发布工作流，支持 txt2img/img2img/inpainting/参考图/放大/视频
- 手绘画布（笔刷、橡皮、取色器、撤销重做、捏合缩放），草图经 $sketch/$mask 占位符合成进工作流
- AI Prompt：调用网关上的 caption/prompt enhancer 工作流扩写提示词
- 参数五级配置（Workflow/Server/App Defaults/Mode Override/Runtime Override），带可搜索 LoRA 选择器

## 适用场景

- 在平板上画草图并生成 AI 图像
- 把手机相册/相机图片作为底图做 img2img 或修补
- 局域网或远程（端口转发/DDNS）连接自己的 ComfyUI 服务器

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Sketch on your Android phone or tablet and turn your drawing into an AI image. The app talks to ComfyUI through the 
> L21: - ✨ **AI generation** — text-to-image, image-to-image (sketch), inpainting, reference-guided generation, upscaling,
> L59: The app does not embed any Stable Diffusion backend. It fetches published **modes** from the gateway, fills the mod

## 星数曲线

```mermaid
xychart-beta
    title "jordenyt/stable_diffusion_sketch 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-15", "2026-12-25", "2027-01-01"]
    y-axis "stars" 127 --> 132
    line [128, 129, 130, 131, 131]
```

2026-12-02 128 → 2027-01-01 131（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `743ccf5d0d70` · [字段定义](../../DATASET.md)*
