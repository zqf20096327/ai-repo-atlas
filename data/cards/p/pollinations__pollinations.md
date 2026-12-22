# pollinations/pollinations

⭐ 5,396 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/pollinations/pollinations) · [官网](https://pollinations.ai) · 组织维护

**面向开发者的开源生成式 AI 平台：一个 API 调多种模型**

开源生成式 AI 平台，通过一个 OpenAI 兼容 API 提供图像、文本、视频、音频、3D、实时与嵌入模型，配套 playground、SDK、CLI 与托管 MCP 服务器，按用量计费。仓库包含 React 网站、API 路由与缓存、认证与计费、模型注册表、沙箱、静态站点托管等模块；支持社区发布自有模型（按生成收费分成 75%）与托管 agent，提供应用 key、余额、消费限额与安全检查机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 OpenAI 兼容 API 覆盖图像/文本/视频/音频/3D/实时/嵌入模型
- 社区模型发布：自带端点接入目录并自定价，获 75% 生成费用分成
- 托管 agent 与 MCP 服务器，按 owner/agent-name 调用
- 提供 SDK、CLI、React hooks 与 Linux 沙箱开发环境

## 适用场景

- 用一个 key 在应用中调用多家图像与文本模型
- 发布自己托管的模型或 agent 到平台目录并通过 API 被调用
- 在 playground 中切换模型对比生成结果
- 通过 MCP 服务器给 agent 接入平台工具

## 场景标签

`模型网关` `图像生成` `视频生成` `语音合成` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Pollinations.ai is an open-source AI platform: one OpenAI-compatible API for image, text, video, audio, 3D, realtim
> L53: |Community models|Bring a model you host to the catalog and set its price.|

## 星数曲线

```mermaid
xychart-beta
    title "pollinations/pollinations 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 5372 --> 5398
    line [5374, 5376, 5382, 5384, 5386, 5390, 5396]
```

2026-12-16 5,374 → 2026-12-22 5,396（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ecf5e5208ba2` · [字段定义](../../DATASET.md)*
