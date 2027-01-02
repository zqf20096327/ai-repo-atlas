# liao96312/teleagent-proxy

⭐ 12 · Go · MIT · 推送 2026-12-21 · [GitHub](https://github.com/liao96312/teleagent-proxy) · 个人维护 · 中文 README

**把 TeleAgent 桌面 App 模型转成本地 OpenAI 兼容接口的反代**

将中国电信 TeleAgent 桌面 App 的模型能力在本机暴露为标准 OpenAI 兼容接口（127.0.0.1:8788/v1），供 pi、Cline、Cursor 等客户端调用 chat-pro/chat-lite/chat-flash 模型。提供两种实现：方案 A 直连云网关，自行补 HMAC 签名并支持调用方自定义 tools；方案 B 冒充 App 前端复用本地 server，出站流量与 App 一致但不可自定义 tools。Go 版对齐 TLS 指纹并复用真实内核会话。README 明示账号被封风险，仅供学习研究，依赖已登录的 TeleAgent App，Windows 环境下运行。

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

- 两种方案：直连云网关（自定义 tools）/ 复用 App 本地 server（低风险）
- Go 版对齐 TLS ClientHello 指纹并使用真实内核会话 ID
- Go 版额外提供生图与视觉端点（/v1/images/generations、image_url）
- 逆向实现本地签名算法 HMAC-SHA256 并提供密钥提取脚本

## 适用场景

- 让 pi/Cline/Cursor 等编码工具调用 TeleAgent 模型
- 在脚本中通过 OpenAI 协议调用 chat-pro 等模型
- 研究该 App 的鉴权与传输层指纹机制

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L30: 把 **TeleAgent（电信 AI「超级智能体」桌面 App）** 的模型能力，在本机暴露成**标准 OpenAI 兼容接口**（`http://127.0.0.1:8788/v1`），让 pi / Cline / Curso
> L94: TeleAgent 的模型端点**本身就是 OpenAI 兼容**的，只在外面套了一层私有鉴权（登录令牌 + HMAC 签名）。反代的核心就是**补上这层鉴权**。

## 星数曲线

```mermaid
xychart-beta
    title "liao96312/teleagent-proxy 星数(近 5 点)"
    x-axis ["2026-10-28", "2026-12-24", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 13
    line [3, 10, 11, 12, 12]
```

2026-10-28 3 → 2027-01-02 12（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b0d0a61442bc` · [字段定义](../../DATASET.md)*
