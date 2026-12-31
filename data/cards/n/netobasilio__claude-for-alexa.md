# netobasilio/claude-for-alexa

⭐ 4 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/netobasilio/claude-for-alexa) · 个人维护

**用已有 Claude 订阅在 Amazon Echo 上对话 Claude 的自托管 Alexa Skill**

私有的 Alexa Skill，运行在用户自己的 Linux/macOS/VPS 上，把 Echo 的语音请求经 Cloudflare Worker 与私有隧道转发到本地 Node.js 服务器，服务器校验 Amazon 签名后调用已登录的 Claude Code（`claude -p`）生成回答。支持多轮对话、联网搜索、葡/英双语，可选 haiku/sonnet/opus 模型与订阅或 API key 两种认证。需 Amazon 开发者账号与 Cloudflare 免费账号；Caddy、systemd 或 Docker 用于后台常驻。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 复用已有 Claude 订阅，无需单独 API key
- Cloudflare Worker + 私有隧道，不开端口、无需域名
- 校验 Amazon 请求签名与 skill 归属，限制文件/命令/MCP 访问
- 长回答暂存机制（说 'continua' 继续），支持 pt-BR/en-US

## 适用场景

- 在 Amazon Echo 上用语音向 Claude 提问并保持多轮对话
- 家庭自托管场景下接入个人 Claude 订阅
- 需要免费公网 HTTPS 入口而无可公网 IP 的环境

## 场景标签

`语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L15: É uma skill da Alexa particular, que roda na sua máquina e responde com o Claude Code. Ela mantém a conversa, pesqu
> L76: 4. Ele roda o `claude -p` com o seu login e devolve a resposta para ser falada.

## 星数曲线

```mermaid
xychart-beta
    title "netobasilio/claude-for-alexa 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-25 3 → 2026-12-31 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `10836a87f8bf` · [字段定义](../../DATASET.md)*
