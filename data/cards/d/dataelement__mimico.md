# dataelement/mimico

⭐ 3 · Python · 推送 2026-12-29 · [GitHub](https://github.com/dataelement/mimico) · 组织维护

**自托管的自主 AI agent，探索递归自我改进（RSI）**

以 Docker Compose 自托管运行的自主 agent 平台：给定目标后可自行构建工具、重写自身插件（Cordis 插件，DSH 加载并可回滚）、创建其他 agent 分工执行长期任务，并通过定时唤醒维持持续运作。内置 Web 控制台支持聊天、目标管理、调度查看、步骤回放与反馈注入，agent 可自主生成仪表盘。默认运行在 DeepSeek Harness 的 sdk-minimal profile 上，模型通过 OpenAI 兼容接口接入，也支持本地 Qwen3 GGUF 离线测试。默认允许外发 HTTPS 访问，可用 MIMICO_NETWORK=offline 关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 可构建工具、重写自身插件并创建其他 agent
- Live Context 允许 agent 编辑下一次请求发送给模型的历史
- web_search 支持 keyless Mwmbl、自托管 SearXNG、Brave/Tavily
- 多语言界面（英/简中/日/西/法）与无需模型即可运行的离线示例

## 适用场景

- 给 agent 一个长期目标并观察其自主拆解、建工具与执行
- 在本地隔离环境中离线体验 agent 工具调用与回放
- 用本地 Qwen3 模型做无 API key 的工具调用测试

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L11: You pick the destination. Mimico finds a way across. Give this AI agent a goal and a few tools, and it can build ne
> L35: New instances run the lead agent and internal agents on the `sdk-minimal` profile of DeepSeek Harness (DSH). Existi
> L91: First steps lets you choose a language before connecting a model. You can skip the walkthrough. The name-guessing g

## 星数曲线

```mermaid
xychart-beta
    title "dataelement/mimico 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `28b3409a6b3e` · [字段定义](../../DATASET.md)*
