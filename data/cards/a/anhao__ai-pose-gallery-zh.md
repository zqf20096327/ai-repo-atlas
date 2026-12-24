# anhao/ai-pose-gallery-zh

⭐ 10,942 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/anhao/ai-pose-gallery-zh) · [官网](https://ai-pose-gallery.anhao.app) · 个人维护 · 中文 README

**AI 绘画创作者的中文角色/姿势参考图库与生图合成工作台**

将ギア等作者的三大 AI 绘画参考图库整合为中英泰三语站点：含 1,000 张原创角色设定卡、420 组姿势三视图（3D人偶/线稿/Depth Anything V2 深度图）、服装库与人像库，共 7,823 条数据、16,666 张本地图片。Web 工作台支持将参考素材组合后直连 Gemini、GPT Image、Qwen、Doubao 与本地 ComfyUI 生成图像；另提供 ComfyUI 自定义节点插件（git clone 至 custom_nodes 即用）与基于 Cloudflare Workers 的零安装 Remote MCP 只读检索服务。角色卡与姿势库为项目自有版权，外部图库需遵循原作者许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7,823 条参考数据 / 16,666 张本地图，纯离线可静态托管
- 双模式合成台：自由组合与角色卡模式，直连 5 大图像生成协议
- ComfyUI 原生插件：4 个自定义节点 + 6,162 条中文弹窗选图器
- 零安装 Remote MCP 服务：外部 Agent 免 API Key 检索并组装生图 Prompt

## 适用场景

- 绘画/AI 生图时查找三视图、姿势深度图与服装参考
- 把角色卡与姿势素材组合后直接调用多家模型生成图像
- 在 ComfyUI 画布内通过节点选图并接入 ControlNet Depth
- 让 Codex/Claude Code 等 Agent 通过 MCP 检索参考图并生成提示词

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L40:  - 内置 **5 大 AI 图像协议直连**（Google Gemini、OpenAI GPT Image、阿里云百炼 Qwen、字节火山方舟 Doubao、**本地 ComfyUI**），生成记录通过 **IndexedDB*
> L41: 4. **原生 ComfyUI 自定义节点插件（`custom_nodes`）** —— 本仓库同时是一个即插即用的 ComfyUI 插件！直接 `git clone` 到 `ComfyUI/custom_nodes/` 即可在 
> L42: 5. **零安装 Remote MCP 服务（`/mcp`）** —— 基于 Cloudflare Workers 暴露标准 **Streamable HTTP MCP** 接口，外部 AI Agent（Codex / Claud

## 星数曲线

```mermaid
xychart-beta
    title "anhao/ai-pose-gallery-zh 星数(近 10 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 10497 --> 10982
    line [10537, 10588, 10642, 10700, 10737, 10763, 10793, 10839, 10875, 10942]
```

2026-12-14 10,537 → 2026-12-24 10,942（+405）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `f2429fd093a8` · [字段定义](../../DATASET.md)*
