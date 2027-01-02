# anhao/ai-pose-gallery-zh

⭐ 13,992 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/anhao/ai-pose-gallery-zh) · [官网](https://ai-pose-gallery.anhao.app) · 个人维护 · 中文 README

**中文 AI 角色参考图库与生图工作台，含 ComfyUI 插件与 MCP 服务**

整合四个 AI 绘画参考图库（1,000 张原创角色卡、1,439 张姿势白模与深度图、3,224 套服装、1,499 张人像，共 7,162 条记录 / 14,022 张本地图），完成三站合一与中英泰韩四语化。内置双模式 AI 角色合成台，直连 Gemini、GPT Image、Qwen、Doubao 与本地 ComfyUI 五种生图通道，生成记录存于浏览器 IndexedDB。同时以 git clone 方式作为 ComfyUI 自定义节点插件运行（4 个选图节点），并经 Cloudflare Workers 暴露只读 Remote MCP 端点供外部 Agent 检索。免责声明限定学习与合法创作用途，默认开启 SFW 安全模式。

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

- 7,162 条参考数据 / 14,022 张本地高清图，中英泰韩四语检索
- 内置 5 大生图协议直连：Gemini、GPT Image、Qwen、Doubao、本地 ComfyUI
- git clone 即插即用的 ComfyUI 插件，提供 4 个选图/配方节点
- 零安装 Remote MCP（Streamable HTTP）服务，8 个只读检索工具

## 适用场景

- 给 AI 绘画流程检索角色三视图、姿势深度图与服装参考
- 在工作台组合人像+服装+姿势素材后一键生成角色图
- 让 Claude Code / Cursor 等 Agent 通过 MCP 检索图库并组装生图 Prompt
- 在 ComfyUI 画布内直接弹窗选参考图并接入 ControlNet Depth

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: > **原创角色卡（1,000 张：13 大分类，正/侧/背三视图 + 隐形人台服装拆解） + 姿势库（1,439 张素体白模 + 1,439 张深度图 Depth） + 服装库（3,224 套：ギア写实 1,407 + Shise
> L43:  - 内置 **5 大 AI 图像协议直连**（Google Gemini、OpenAI GPT Image、阿里云百炼 Qwen、字节火山方舟 Doubao、**本地 ComfyUI**），生成记录通过 **IndexedDB*
> L110: 本站提供公开、只读、免 API Key 的 **Remote MCP（Model Context Protocol · Streamable HTTP）** 服务，让外部 AI 客户端和 Agent 直接检索全站 **7,162

## 星数曲线

```mermaid
xychart-beta
    title "anhao/ai-pose-gallery-zh 星数(近 17 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10221 --> 14020
    line [10537, 10588, 10642, 10700, 10737, 10763, 10793, 10839, 10875, 10942, 11005, 11120, 11312, 11930, 13346, 13704, 13704]
```

2026-12-14 10,537 → 2027-01-02 13,704（+3,167）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `3eb57913de1d` · [字段定义](../../DATASET.md)*
