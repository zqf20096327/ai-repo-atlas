# sandogeek/cursor-byok-next

⭐ 35 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/sandogeek/cursor-byok-next) · 个人维护 · 中文 README

**在 Grok Build（原 Cursor）编辑器中接入自有模型 API 的本地代理**

Rust 编写的桌面应用，通过本地接管（takeover）机制将编辑器的模型请求路由到用户自配的 provider：支持 OpenAI Chat Completions/OpenAI Responses/Anthropic Messages/Gemini GenerateContent 四种协议，提供模型发现、API 协议探测与本地 CA 初始化流程。附带调用记录统计（token 用量、缓存命中率、估算成本）。仅解密 *.cursor.sh 域名流量，密钥与证书存于本地目录。非官方项目，与 Cursor 无关联。发布版无需 Rust/NSH 即可运行，Linux 需 GTK 4.14+ 与 glibc 2.39+。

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

- 支持 OpenAI/Anthropic/Gemini 四种聊天 API 协议并可自动探测
- 本地接管：写入受管代理条目并为 agent-host-daemon 添加代理钩子
- 调用统计面板：按模型/日期查看 token、缓存命中率与估算成本
- 可选 grokk 启动器让 Grok CLI 走本地代理

## 适用场景

- 在编辑器模型选择器中使用自配的模型 API
- 统计本机模型调用的 token 消耗与成本
- 让 Grok CLI 的请求经本地代理路由

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L3: Use your own model API in **Grok Build** (formerly Cursor). Add a provider, select its model in the editor’s model p
> L21: 3. **Enable takeover.** Once the CA is ready, turn on the switch in the status card. This writes a managed proxy en
> L40: The desktop app uses Rust and Native Shell (NSH). Install rustup and the NSH CLI 0.9.0. The repository pins Rust 1.

## 星数曲线

```mermaid
xychart-beta
    title "sandogeek/cursor-byok-next 星数(近 17 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 1 --> 38
    line [4, 5, 11, 12, 16, 19, 21, 23, 25, 27, 28, 29, 30, 31, 32, 35, 35]
```

2026-12-07 4 → 2027-01-02 35（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f4e5efb0713f` · [字段定义](../../DATASET.md)*
