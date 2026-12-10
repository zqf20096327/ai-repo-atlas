# che59064-spec/YingLiu-ComfyUI-Canvas

⭐ 4 · JavaScript · MIT · 推送 2026-11-21 · [GitHub](https://github.com/che59064-spec/YingLiu-ComfyUI-Canvas) · 个人维护 · 中文 README

**为 ComfyUI 用户提供中文无限画布编排图片视频创作**

一个连接本机 ComfyUI 的画布式前端：把导出的工作流 JSON 导入为卡片，在无限画布中拖拽素材、连线并触发生成，生成由用户自己的 ComfyUI 执行。功能含多画布、动作视频分段接续（末帧引导下一段）、FFmpeg 视频拼接、3D 导演台摆位参考，以及自配 OpenAI 兼容/Anthropic/Ollama 接口的双语提示词优化。Windows 提供便携包，也可浏览器方式运行；生成所需的节点与模型需自行准备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多画布工作流卡片编排，导入 ComfyUI 普通/API JSON 生成
- H3 动作工作流分段接续：末帧引导下一段开头
- 3D 导演台生成 12 人偶 8 机位的摆位参考图
- 可自配 OpenAI 兼容、Anthropic、Ollama 接口做提示词优化

## 适用场景

- 用中文界面组织和管理自己的 ComfyUI 工作流
- 把动作视频拆成多段接续生成人物视频
- 用 3D 摆位参考图辅助生成构图
- 在画布上拼接视频片段产出成片

## 场景标签

`图像生成` `视频生成` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: 把 ComfyUI 工作流放进中文无限画布，用卡片、素材和连线编排图片与视频创作。
> L5: 支持多个独立画布、3D 导演台摆位、素材收纳、视频片段拼接、专业模式同步，以及可自行配置 AI API 的双语提示词优化。图片和视频生成仍由你自己的 ComfyUI 执行。
> L51: 把 ComfyUI 导出的普通 JSON 或 API JSON 导入工作流库，再添加到画布。将图片、视频素材拖进画布，从素材卡片的圆点连到工作流卡片，选中卡片即可修改常用参数并生成。完成后，作品出现在画布和“素材与作品”中；点击连

## 星数曲线

```mermaid
xychart-beta
    title "che59064-spec/YingLiu-ComfyUI-Canvas 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-10"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-05 4 → 2026-12-10 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `25df20067b44` · [字段定义](../../DATASET.md)*
