# crackallergicaleinstein/crackagravity

⭐ 4 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/crackallergicaleinstein/crackagravity) · 个人维护

**将 Antigravity 订阅额度转为本地 OpenAI/Claude 兼容 API**

读取 Windows 凭据管理器中 Antigravity 客户端留下的 OAuth refresh token，直接向 Google 后端发送单一 HTTPS 请求，去除客户端自带的系统提示、工具声明与监控调用，把订阅额度以 localhost 上的 OpenAI 兼容与 Claude 兼容 API 暴露。提供密钥管理、额度查询端点与带推理面板的聊天界面。运行需 Windows、Node 20+ 及一次 Antigravity 客户端登录；Linux/macOS 需手动提供 token。README 自述该用法是否违反 Google 条款由用户自行判断。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 OpenAI 与 Claude 兼容端点（/v1/chat/completions、/v1/messages）
- 扫描 wincred 凭据并自动刷新 refresh token，无需客户端常驻
- 支持 thinking budget 数值调节与 reasoning 流式输出
- 凭据链、二进制指纹与上游端点在厂商更新后自动重新推导

## 适用场景

- 在 Cline、aider 或自己的脚本里复用已有的 Antigravity 订阅额度
- 本地查看各模型的真实额度桶与用量
- 不带厂商系统提示开销地调用订阅覆盖的模型

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L34: exposed as a normal OpenAI + Claude compatible API on localhost. If you already
> L177: |`POST /v1/chat/completions`|OpenAI: stream, non-stream, `tools`, `tool_choice`, `reasoning_effort`, `thinking_bud
> L178: |`POST /v1/messages`|Claude: stream, non-stream, `tools.input_schema`, `thinking.budget_tokens`|

## 星数曲线

```mermaid
xychart-beta
    title "crackallergicaleinstein/crackagravity 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-06 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `aaf4164389c0` · [字段定义](../../DATASET.md)*
