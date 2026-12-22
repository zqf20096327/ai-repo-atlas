# T-Onix/opencode-provider-manager

⭐ 6 · TypeScript · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/T-Onix/opencode-provider-manager) · 个人维护

**OpenCode 插件：在 TUI 中添加管理自定义 AI Provider**

一个 OpenCode 插件，通过交互式 TUI 向 OpenCode 添加、发现和管理自定义 AI Provider，免去手工编辑 opencode.json。流程为：输入 Provider 名称与 base URL、粘贴 API key、从端点的 /models 响应中选取模型后保存。提供者记录存于插件存储而非配置文件。安全机制包括：模型发现在本地 TUI 进程运行、阻止重定向以避免密钥转发、向非本地 HTTP 端点发送密钥前需确认。仅支持 OpenAI 兼容的 Chat Completions 与 Bearer 认证，密钥存储未加密。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TUI 交互式添加 Provider，免编辑 opencode.json
- 从 GET /models 响应实时拉取并选取模型
- 模型发现在本地 TUI 进程运行，重定向被阻止
- /provider 可列出与移除已添加的 Provider

## 适用场景

- 为 OpenCode 接入自定义 OpenAI 兼容端点
- 在终端界面浏览并挑选可用的模型列表
- 统一管理 OpenCode 中已配置的 Provider

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Add custom OpenAI-compatible providers to OpenCode from the TUI. No `opencode.json` editing
> L76: Requires the OpenCode V2 plugin API (`@opencode/plugin`)

## 星数曲线

```mermaid
xychart-beta
    title "T-Onix/opencode-provider-manager 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-15", "2026-12-18", "2026-12-22"]
    y-axis "stars" 3 --> 7
    line [4, 5, 6, 6]
```

2026-12-10 4 → 2026-12-22 6（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `e44ce71e0774` · [字段定义](../../DATASET.md)*
