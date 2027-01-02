# zhengbi333/antigravity-extra-model

⭐ 4 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/zhengbi333/antigravity-extra-model) · 个人维护 · 中文 README

**为 Google Antigravity 接入自有 OpenAI/Claude/DeepSeek/Ollama API 的插件**

以官方插件/MCP App 形式运行的 Antigravity 扩展，解决其默认不支持自定义第三方 API 端点与密钥的问题：内置侧边栏面板配置 Base URL 与 API Key，自动拉取模型列表并按模态/推理档位启停模型；把外部模型转为子代理与 /swarm 协作成员，负责架构评审、调试、多模态分析等任务。密钥本地存储、对 LLM 上下文不可见，声明零遥测，仅 Stdio 通信、无后台进程。需 Antigravity 与 Node.js 20+，支持发布包免构建安装或源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置面板配置自定义端点，自动发现并启停模型，密钥经 visibility:["app"] 工具隔离于 LLM 上下文外
- 将外部模型接入子代理与 /swarm 工作流，支持 Auto/Manual 分派切换
- 默认 SSE 流式传输，支持 OpenAI/Anthropic/Gemini 提示缓存协议与可配置超时（5–3600 秒）
- 声明零遥测，仅向用户配置的端点发请求，Stdio 生命周期随宿主退出

## 适用场景

- 在 Antigravity 中使用自己的 OpenAI/Claude/DeepSeek 密钥和 URL
- 让本地 Ollama 模型作为 /swarm 团队成员参与跨模型评审
- 在多模态任务中调用外部视觉/音频/图像生成模型而不占用宿主 token

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: Google Antigravity does not natively let you plug in your own third-party API URLs and keys (OpenAI, Claude, DeepSe
> L13: - **Turn external models into subagents & `/swarm` teammates**: Antigravity's native agent remains your hands (read
> L39: - **Google Antigravity** (Desktop App, IDE, or `agy` CLI)

## 星数曲线

```mermaid
xychart-beta
    title "zhengbi333/antigravity-extra-model 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-17 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `9d940ed33e13` · [字段定义](../../DATASET.md)*
