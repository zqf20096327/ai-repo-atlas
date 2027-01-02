# impa365/museai-router

⭐ 5 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/impa365/museai-router) · 个人维护

**为开发者提供 muse.ai 的 OpenAI 兼容本地 API 网关**

用 FastAPI 实现的本地 API 服务，通过浏览器扩展导入 muse.ai 会话 cookie，再用 Playwright 无头浏览器自动化访问 muse.ai，对外暴露 OpenAI 风格的 /v1/chat/completions、/v1/responses、/v1/messages、图像生成/编辑与视频生成端点。支持多账号 LRU 调度、故障切换、按账号/模型的 API key 限额、会话到 muse.ai 线程的映射，以及带登录与审计的 /admin 管理面板。README 明确声明非官方 API，可能违反 muse.ai 服务条款，存在账号被封风险；请求在同一账号内串行执行，视频生成会阻塞聊天。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容端点：chat completions、responses（Codex）、messages（Anthropic 格式）
- 图像生成/编辑与视频生成，支持异步任务队列与轮询
- 多账号管理：LRU 调度、failover、按账号代理与配额读取
- Fernet 加密 cookie 保管库、按账号/模型的 API key 与管理面板

## 适用场景

- 用 OpenAI SDK 或 LangChain 等现有客户端调用 muse.ai 的聊天与图像能力
- 通过 n8n、OpenCode、Cline 等工具接入 muse.ai 会话并保持多轮上下文
- 管理多个 muse.ai 账号的会话、密钥与每日用量限额

## 场景标签

`模型网关` `图像生成` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L5: API local no estilo OpenAI para o **muse.ai**, usando a sessão importada pela extensão **Muse Router Connector**.
> L22: Cliente (OpenAI SDK/curl)  → POST /v1/chat/completions → muse.ai (Playwright headless)
> L50: |Multi-conta + failover + proxy por conta|✅|

## 星数曲线

```mermaid
xychart-beta
    title "impa365/museai-router 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-12 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `c00611c9312d` · [字段定义](../../DATASET.md)*
