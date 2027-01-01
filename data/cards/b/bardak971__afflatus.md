# bardak971/afflatus

⭐ 35 · TypeScript · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/bardak971/afflatus) · 个人维护

**自托管的图片/视频创作工作室，前置自有 ComfyUI**

在用户自有的 ComfyUI 之上运行的创作工作室：保留 ComfyUI、模型与节点包完成渲染，Afflatus 提供媒体库、每个模型的参数表单、掩码绘制与局部修复、X/Y/Z 网格出图、时间线剪辑器与导出（可输出 DaVinci Resolve/Premiere/Kdenlive 格式的 zip）。渲染任务经统一队列分发到本机 GPU、其他 PC 或租用的 pod。以小型服务器+数据目录形式运行，支持容器部署；0.8 起支持 agent 经 MCP 驱动。许可证 AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个模型一张表单：SDXL/FLUX/Krea 2/Qwen Image/Z-Image/MOSS-Image 出图，MiniMax H3/LTX/Wan 2.2 视频
- 时间线编辑器：跨模型片段衔接、joins 指标测量、Regenerate 局部重生成
- 智能队列把任务分发到多个 ComfyUI 实例（本机/其他 PC/租用 pod）
- Prompt kit 人物/地点/风格设定与库内搜索（model:/lora:/prompt: 等）

## 适用场景

- 在自己的 PC 上用 ComfyUI 模型批量出图并保留每次渲染的完整参数
- 把多段 AI 生成片段在时间线上剪成完整影片并导出
- 多 GPU/多机环境下用统一队列调度渲染任务

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L4:  A studio with a library, a form per model and a timeline that makes real videos. Free, on your own PC.
> L15: You keep ComfyUI, your models and your node packs; they do all the rendering. Afflatus is the studio around them: a
> L17: It is one small server and a folder of data, on your PC or in a container.

## 星数曲线

```mermaid
xychart-beta
    title "bardak971/afflatus 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-12", "2026-12-26", "2027-01-01"]
    y-axis "stars" 21 --> 36
    line [22, 23, 34, 35, 35]
```

2026-12-02 22 → 2027-01-01 35（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `46ae15c992d5` · [字段定义](../../DATASET.md)*
