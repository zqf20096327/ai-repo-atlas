# lucafoscili/lf-nodes

⭐ 36 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/lucafoscili/lf-nodes) · 个人维护

**ComfyUI 自定义节点套件：增强交互 UX、客户端 LLM 聊天与图像编辑**

面向 ComfyUI 的自定义节点套件，涵盖分析统计、CivitAI 元数据管理、图像滤镜与编辑、JSON/latent 操作、逻辑控制、seed 生成、区域选择及视觉小说叙事图等十余类节点。其中 LLM 节点（如 Messenger）连接本地运行的 LLM 端点并管理角色。前端基于 Stencil.js webcomponents 库，编译产物随包附带；另含默认关闭、需环境变量开启的 Workflow Runner 小应用。安装支持 ComfyUI Manager 或手动 ZIP/Git clone，手动方式需自行安装 Python 依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 客户端 LLM 聊天节点，连接本地 OpenAI 兼容端点并管理角色
- 交互式图像编辑节点（LF_LoadAndEditImages），支持 inpainting 与亮度/对比度等调整
- Workflow Runner 小应用，默认关闭、通过环境变量开启并可注册自定义工作流
- Primitive 历史记录、CivitAI 元数据抓取与保存、工作流 JSON 预检脚本

## 适用场景

- 在 ComfyUI 工作流中途加载并编辑图像再传给下游节点
- 在 ComfyUI 内与本地 LLM 进行聊天交互
- 追踪 checkpoint/LoRA 使用情况与图像直方图
- 将 ComfyUI 工作流打包为带输入输出表单的小应用

## 场景标签

`图像生成` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: A suite of custom nodes for ComfyUI aimed at enhancing user experience with more interactive and visually engaging 
> L26: - **LLM nodes**: Interface with locally running LLMs, like the Messenger node, which also manages characters.
> L168: The image editor node (`LF_LoadAndEditImages`) allows users to load images from disk and perform editing operation

## 星数曲线

```mermaid
xychart-beta
    title "lucafoscili/lf-nodes 星数(近 2 点)"
    x-axis ["2026-11-08", "2026-12-08"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-11-08 36 → 2026-12-08 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `4ae496bb9934` · [字段定义](../../DATASET.md)*
