# clawpai/mi-paiai

⭐ 50 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/clawpai/mi-paiai) · 个人维护 · 中文 README

**把小爱音箱接入任意 OpenAI 兼容大模型的网关**

开源社区项目，将小米小爱音箱的对话请求转发到任意 OpenAI 兼容大模型接口。每台音箱运行独立 Node.js 子进程，实现账号、令牌、上下文与模型配置隔离；提供网页控制台管理 AI 服务、音箱、语音合成与日志，配置保存后热重载生效，无需重启容器。支持语音序号/名称切换模型与调整思考等级，指令本地拦截不消耗 Token。部署以 Docker Compose / docker run 为主，亦可源码构建。非官方项目，小米接口变动可能影响功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多音箱进程级隔离，支持单台独立重启与崩溃自恢复
- 内置 35+ AI 厂商预设，兼容任意 OpenAI 兼容接口
- 语音切换模型与思考等级，指令本地拦截不消耗 Token
- 配置保存即热生效，含安全加固（SSRF/CSRF 防护、密钥脱敏、非 root 只读容器）

## 适用场景

- 让家里的小爱音箱用自选大模型回答问题
- 在 NAS 上用 Docker 同时管理多台音箱并各自配置模型
- 不掏 API 之外的费用，搭配 Ollama 等本地模型离线使用
- 动嘴切换不同模型或开关深度思考

## 场景标签

`聊天机器人` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L1: mi-paiai — 完全免费的开源小爱音箱大模型网关
> L48:  开箱即用支持 OpenAI、Claude、Gemini、DeepSeek、Grok、智谱 GLM、通义千问、Kimi、豆包、混元、OpenRouter、New API、Ollama、LM Studio 等任意 OpenAI 兼容

## 星数曲线

```mermaid
xychart-beta
    title "clawpai/mi-paiai 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-19", "2026-12-22", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 40 --> 51
    line [41, 42, 44, 46, 47, 48, 49, 50, 50]
```

2026-12-04 41 → 2027-01-02 50（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `e8106fc3d24c` · [字段定义](../../DATASET.md)*
