# devararishivian/opencode-omniroute

⭐ 3 · TypeScript · MIT · 推送 2026-11-21 · [GitHub](https://github.com/devararishivian/opencode-omniroute) · [官网](https://www.npmjs.com/package/@devvara/oc-omniroute-plugin) · 个人维护

**OpenCode V2 插件：连接 OmniRoute 网关并整理模型选择器**

面向使用 OmniRoute 网关的 OpenCode 用户：通过 npm/bun 安装到项目或全局配置目录后，插件从网关拉取模型列表，过滤图像生成、embedding、音视频等非对话模型，将 effort 分档折叠进 OpenCode 原生变体选择器，并统一命名格式、修正虚假 Free 标签。可选启用基于网关 REST 端点的 web search/fetch 工具，无需额外 MCP 服务器，fetch 失败时可回退到 OpenCode 原生实现。需 OpenCode >=2.1.0、OmniRoute >=3.8.52、Node>=22 或 Bun>=1.4。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 过滤非对话模型并折叠 effort 分档，保持模型选择器整洁
- 从网关读取 reasoning effort 档位（low 到 max）并接入原生选择器
- 内置 REST web search/fetch 工具，带权限检查与原生回退
- 单一 API key 覆盖推理、搜索与元数据接口

## 适用场景

- 用 OmniRoute 网关接入 OpenCode 时整理数百个模型条目
- 给 OpenCode 编码 agent 添加无需 MCP 的联网搜索与抓取能力
- 从旧的 @omniroute/opencode-plugin-v2 迁移配置

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: A fast, clean OpenCode V2 plugin for OmniRoute.
> L11: It connects OpenCode directly to your OmniRoute gateway, keeps your model picker clean and organized, and optionall
> L244: |**OmniRoute Gateway**|`>=3.8.52`|`3.8.54`|Direct REST inference, pricing/metadata, and web tools|

## 星数曲线

```mermaid
xychart-beta
    title "devararishivian/opencode-omniroute 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-04"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-04 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `efe3f31d2434` · [字段定义](../../DATASET.md)*
