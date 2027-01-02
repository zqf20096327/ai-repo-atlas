# yuhxuiao/agy-acp-gateway

⭐ 43 · Go · MIT · 推送 2026-12-28 · [GitHub](https://github.com/yuhxuiao/agy-acp-gateway) · 个人维护 · 中文 README

**单二进制 Go 网关：让编程客户端复用 Google AI 订阅额度**

将未修改的 Google Antigravity CLI（agy）ACP 与 Google AI Ultra 第三方 OAuth（pi-ultra/*）转换为 Anthropic、OpenAI、Gemini 三种标准 API 格式的自托管网关。提供 :18890 API 端口与 :18891 多账号管理控制台，支持账号池调度、代理区域校验、配额遥测与工具调用桥接。依赖官方 agy 或 Pi CLI 作为上游；Windows 仅支持 WSL2；控制台界面标签当前为中文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制 Go 网关（linux/darwin amd64/arm64），内嵌管理控制台
- 同时暴露 Anthropic /v1/messages、OpenAI /v1/chat/completions 与 Gemini /v1beta 接口
- 双上游通道：官方 agy ACP 与 pi-ultra/* OAuth，凭据与代理隔离
- 多账号池支持 quota-balanced/round-robin/least-loaded 等调度策略

## 适用场景

- 让 Claude Code、Codex CLI、Cursor 等客户端走已有的 Google AI Pro/Ultra 订阅
- 在 Linux 服务器自托管多账号网关并分摊配额
- 为团队统一提供 Anthropic/OpenAI/Gemini 兼容端点

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L4:  One single-binary Go gateway exposing standard Anthropic , OpenAI , and Google Gemini APIs backed by two isolated o
> L28: Most coding agents lock you into either a single IDE or raw API billing. `agy-acp-gateway` runs on your laptop or L

## 星数曲线

```mermaid
xychart-beta
    title "yuhxuiao/agy-acp-gateway 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 20 --> 45
    line [22, 26, 27, 29, 31, 32, 33, 34, 36, 37, 38, 39, 40, 41, 40, 41, 42, 43, 43]
```

2026-12-03 22 → 2027-01-02 43（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `bc896271c8fc` · [字段定义](../../DATASET.md)*
