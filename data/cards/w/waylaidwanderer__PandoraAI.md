# waylaidwanderer/PandoraAI

⭐ 855 · Vue · MIT · 推送 2026-05-29 · [GitHub](https://github.com/waylaidwanderer/PandoraAI) · [官网](https://github.com/waylaidwanderer/node-chatgpt-api) · 个人维护

**基于 node-chatgpt-api 的多 AI 网页聊天客户端**

基于 Nuxt 3（Vue 3）构建的 Web 聊天客户端，通过 node-chatgpt-api 后端与多种 AI 系统对话，支持 gpt-3.5-turbo、text-davinci-003、ChatGPT 与 Bing 等客户端。可为每个客户端创建多个自定义预设；全部数据存于浏览器本地存储，无需账号，支持导入导出到其他设备。也兼容其他实现相同端点的 API 服务器。需先安装依赖、运行 node-chatgpt-api 服务端并配置 .env 中的 API_BASE_URL，再以 npm run dev 或 npm run build 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 node-chatgpt-api 与多种 AI 系统对话
- 支持为每个客户端创建多个自定义预设
- 数据存于本地存储，无需账号且可导入导出
- 兼容其他端点兼容的 API 服务器实现

## 适用场景

- 在网页端同时使用多个 AI 客户端聊天
- 为不同 AI 配置自定义预设切换使用
- 无账号、本地保存对话数据的使用方式

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L5: PandoraAI is a web chat client powered by node-chatgpt-api, allowing users to easily chat with multiple AI systems w
> L61: 2. Run the API server from node-chatgpt-api.

## 星数曲线

```mermaid
xychart-beta
    title "waylaidwanderer/PandoraAI 星数(近 7 点)"
    x-axis ["2026-11-01", "2026-11-10", "2026-11-11", "2026-11-21", "2026-11-27", "2026-11-30", "2026-12-04"]
    y-axis "stars" 852 --> 856
    line [854, 853, 854, 853, 854, 855, 855]
```

2026-11-01 854 → 2026-12-04 855（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-21 · 置信度 high · 依据 README sha `e4fb2cae0ce1` · [字段定义](../../DATASET.md)*
