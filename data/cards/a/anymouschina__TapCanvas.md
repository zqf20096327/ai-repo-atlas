# anymouschina/TapCanvas

⭐ 761 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/anymouschina/TapCanvas) · [官网](https://tapcanvas.uk/) · 个人维护 · 中文 README

**面向AI影视与漫剧创作者的Agent原生无限画布，一键成片**

社区版（MIT）提供一个基于 React Flow 的无限节点画布工作流，将一句话创意或小说原文经角色锁定、分镜、配音、视频生成到合成成片串成流水线；Agent 运行时通过 /public/agents/chat 接口按真实项目状态调度 Skills、MCP 与子代理。文本、图像、视频、音频模型经统一网关（apps/new-api）接入与计量，需自行配置模型渠道。提供 Docker 一键部署与源码开发路径；商业在线版与桌面端 TapCanvas Pro 为独立产品，不在本仓库协议内。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 节点画布与创作流水线双视图，覆盖剧本→角色场景→分镜→视频→成片
- Agent 原生执行：按项目状态自主调度 Skills、MCP 与子代理
- 统一多模型网关（apps/new-api）统一接入、计量与动态下发模型
- 可追溯资产：版本、生成历史、任务账本、断点续跑

## 适用场景

- 把小说章节或一句话创意批量制成可发布的漫剧短视频
- 用节点画布编排角色锁定、分镜与视频生成的多步生产流程
- 自托管部署带多模型网关的视频生产流水线

## 场景标签

`模型网关` `工作流自动化` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L27: TapCanvas 将一句话创意、小说章节、角色与场景资产、分镜设计、配音、视频生成与最终合成收敛进同一个**可追溯、可微调的节点画布工作流**。Agents 会读取真实项目状态，自主调度 Skills、子代理与工具链完成多步生产
> L147: - **Agent 原生执行（DeepSeek Harness Bridge）**：`POST /public/agents/chat` 统一接入 Agents 运行时，按真实项目与画布状态自主调度 Skills、MCP、子代理
> L149: - **统一多模型网关（鲁班 API）**：文本、图像、视频与音频模型由 `apps/new-api` 统一接入、计量与动态下发，前端不写死模型列表。

## 星数曲线

```mermaid
xychart-beta
    title "anymouschina/TapCanvas 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18"]
    y-axis "stars" 747 --> 761
    line [748, 750, 755, 756, 759, 760]
```

2026-12-10 748 → 2026-12-18 760（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `88eb5fb352ff` · [字段定义](../../DATASET.md)*
