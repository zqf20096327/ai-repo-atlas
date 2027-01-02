# techysy/hermes-fry-cards

⭐ 22 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/techysy/hermes-fry-cards) · 个人维护 · 中文 README

**为 Hermes Agent Gateway 提供飞书流式卡片输出的插件**

这是面向 Hermes Agent Gateway 的飞书/Lark 流式卡片插件：通过 AST hook 注入机制，将 Agent 输出渲染为飞书 CardKit v2.0 流式互动卡片，支持打字机逐字渲染、思考与工具调用交错展示、统一折叠面板、Markdown 防爆与拆卡续流。提供 Studio 可视化 Web 配置台、群聊安全边界与 CLI 管理命令。要求已部署 Hermes Gateway，安装时需定位网关实际使用的 venv 解释器，注入后需重启网关生效。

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

- 通过 AST hook 注入将 Agent 输出升级为飞书 CardKit v2.0 流式卡片
- Markdown 防爆引擎：18KB 字节级预算与超限表格无损重排
- Studio Web 控制台：表单化配置与真实 Builder 渲染预览
- 群聊安全边界拦截敏感凭据输出（支持白名单群放行）

## 适用场景

- 在飞书群/私聊中实时流式查看 Agent 推理与工具调用过程
- 管理飞书卡片输出中 API Key、内网 IP 等敏感信息泄露
- 通过 Web 控制台可视化配置卡片布局与模型别名

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L14: > **这是什么**：一个专为 Hermes Agent Gateway 定制的**飞书流式卡片插件**。通过底层 AST hook 注入机制，在不侵入破坏 Hermes 核心的前提下，将 Agent 的每一次输出升级为飞书 Ca
> L3: **Hermes Gateway 飞书 / Lark 流式卡片插件：CardKit v2.0 实时打字机流式输出 · 思考与工具交错统一面板 · Markdown 防爆引擎 · Studio 可视化工作坊**

## 星数曲线

```mermaid
xychart-beta
    title "techysy/hermes-fry-cards 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-31", "2027-01-02"]
    y-axis "stars" 18 --> 24
    line [19, 20, 22, 23, 22, 22]
```

2026-12-03 19 → 2027-01-02 22（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `a3b9295744f7` · [字段定义](../../DATASET.md)*
