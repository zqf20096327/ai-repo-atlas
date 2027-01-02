# anymouschina/TapCanvas

⭐ 768 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/anymouschina/TapCanvas) · [官网](https://tapcanvas.uk/) · 个人维护 · 中文 README

**供 AI 影视/漫剧创作者用的 MCP 可控无限节点画布**

TapCanvas 是一个类似 ComfyUI 的可视化节点无限画布（MIT 社区版），原生通过 Streamable HTTP MCP 接口（/public/mcp）供 Claude Code、Claude Desktop、OpenAI Codex、Cursor 等客户端读写节点与连线。画布内收敛小说改写、角色/场景资产锁定、结构化分镜、出图出视频、配音字幕与合成，社区版含 Docker 自托管全栈、多模型网关与 3D 导演台；桌面端与在线版 TapCanvas Pro 为独立商业产品，提供更多 MCP 工具、剪辑导出与自动发行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 /public/mcp（Streamable HTTP）接口，MCP 客户端一行命令接入并读写画布
- 节点画布与创作流水线双视图：剧本→角色场景→分镜→视频片段→成片
- 统一多模型网关（apps/new-api）对文本/图像/视频/音频模型计量与下发
- 一键 Docker 部署脚本，支持 amd64/arm64 与本地源码构建

## 适用场景

- 小说按章转视频/AI 漫剧制作中锁定角色与场景资产
- 让 Claude Code 或 Cursor 通过 MCP 直接编排画布节点出图出视频
- 自托管开源社区版搭建多模态内容生产流水线

## 场景标签

`视频生成` `图像生成` `多模态` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  类似 ComfyUI 的节点式无限画布，原生支持 Claude（克劳德）/ Codex / Cursor 通过 MCP 直接操控
> L30: TapCanvas 是一个**类似 ComfyUI 的可视化节点无限画布**，但原生为 **Claude（克劳德 / Claude Code / Claude Desktop）、OpenAI Codex、Cursor 等 AI A
> L46: - **开源社区版（MIT）内置 `/public/mcp`（Streamable HTTP）**：开箱支持通过 `ask_tapcanvas`（指定 `canvasProjectId` / `canvasFlowId`）把画布编

## 星数曲线

```mermaid
xychart-beta
    title "anymouschina/TapCanvas 星数(近 17 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 746 --> 770
    line [748, 750, 755, 756, 759, 760, 761, 762, 763, 761, 762, 763, 764, 765, 767, 768, 768]
```

2026-12-10 748 → 2027-01-02 768（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `80d26d7b9720` · [字段定义](../../DATASET.md)*
