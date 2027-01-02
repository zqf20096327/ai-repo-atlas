# lucafoscili/lf-nodes

⭐ 36 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/lucafoscili/lf-nodes) · 个人维护

**面向 ComfyUI 的自定义节点套件，增强交互与工作流体验**

一套 ComfyUI 自定义节点，覆盖分析可视化、CivitAI 元数据管理、图像滤镜与编辑（含简单 inpaint）、JSON 处理、潜变量编解码、逻辑控制、primitive 历史记录、种子生成、区域选择等类别，并提供可视小说叙事图节点与可配置鉴权的 Workflow Runner 迷你应用（默认关闭，需环境变量启用）。安装经由 ComfyUI Manager 或 ZIP/git clone 加 pip 依赖。前端已编译随包发布，仅重建时需 Node.js/Yarn；节点对可读写目录与可达端点设有白名单约束。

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

- 图像编辑节点支持磁盘加载、inpaint 与饱和度/亮度/对比度调整
- LLM 节点对接本地 OpenAI 兼容端点，Messenger 节点可管理角色
- primitive 节点提供历史记录，Workflow Runner 支持外部工作流注册与队列前预检
- 文件读写路径与端点主机采用白名单约束机制

## 适用场景

- 在 ComfyUI 工作流中插入交互式图像编辑与区域选择步骤
- 工作流中通过本地 LLM 端点进行对话或转录
- 为模型资源选择器展示 CivitAI 元数据
- 把可复用工作流打包成带输入输出表单的迷你应用

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L11: A suite of custom nodes for ComfyUI aimed at enhancing user experience with more interactive and visually engaging 
> L26: - **LLM nodes**: Interface with locally running LLMs, like the Messenger node, which also manages characters.

## 星数曲线

```mermaid
xychart-beta
    title "lucafoscili/lf-nodes 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-12-03 36 → 2027-01-02 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9c673101e911` · [字段定义](../../DATASET.md)*
