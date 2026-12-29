# anhao/ai-pose-gallery-zh

⭐ 11,930 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/anhao/ai-pose-gallery-zh) · [官网](https://ai-pose-gallery.anhao.app) · 个人维护 · 中文 README

**AI 绘画创作者的中文角色/姿势/服装/人像参考图库与合成台**

将三个日文 AI 绘画参考站整合中文化的 4 合 1 图库：1,000 张原创角色设定卡（三视图+服装拆解）、1,439 张姿势白模与深度图、3,224 套服装、1,499 位人像，共 14,022 张本地高清图，支持中英泰三语检索。内置 Web 合成台按「人像+服装+姿势」或角色卡模式自动组装中文提示词，直连 Gemini、GPT Image、Qwen、Doubao 与本地 ComfyUI 五类图像接口；同时提供 ComfyUI 自定义节点插件与零安装 Remote MCP 只读检索服务。默认开启 SFW 安全模式，图库含部分 18+ 内容。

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

- 7,162 条参考数据 / 14,022 张本地高清图，中英泰三语检索
- 双模式 AI 合成台直连 Gemini / GPT Image / Qwen / Doubao / 本地 ComfyUI 五类接口
- ComfyUI 原生自定义节点（4 个），git clone 即用且无需额外 Python 依赖
- 零安装 Remote MCP（/mcp）只读服务，供 Codex / Claude Code / Cursor 等 Agent 检索并组装生图 Prompt

## 适用场景

- 为 AI 绘画查找三视图角色卡、姿势深度图与服装参考
- 在 Web 合成台组合参考图后一键生成角色图像
- 通过 MCP 让本地 AI Agent 检索图库并组装生图提示词
- 在 ComfyUI 画布内弹窗选图并接入 ControlNet Depth

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L1: # AI 角色参考与合成工作台 · 中文版（4合1）
> L41:  - 内置 **5 大 AI 图像协议直连**（Google Gemini、OpenAI GPT Image、阿里云百炼 Qwen、字节火山方舟 Doubao、**本地 ComfyUI**），生成记录通过 **IndexedDB*
> L43: 5. **零安装 Remote MCP 服务（`/mcp`）** —— 基于 Cloudflare Workers 暴露标准 **Streamable HTTP MCP** 接口，外部 AI Agent（Codex / Claud

## 星数曲线

```mermaid
xychart-beta
    title "anhao/ai-pose-gallery-zh 星数(近 15 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 10398 --> 12069
    line [10537, 10588, 10642, 10700, 10737, 10763, 10793, 10839, 10875, 10942, 11005, 11120, 11312, 11930, 11930]
```

2026-12-14 10,537 → 2026-12-29 11,930（+1,393）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `93aef3340482` · [字段定义](../../DATASET.md)*
