# ninadphalak/LLM-Shield-Proxy

⭐ 22 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/ninadphalak/LLM-Shield-Proxy) · [官网](https://llmshieldproxy.com) · 个人维护

**自托管代理：在 LLM 请求中替换个人数据与密钥，回复中还原**

自托管的 Apache 2.0 HTTP 代理：请求离开本机网络前，将检测到的卡号、邮箱、电话、SSN、API key 等替换为替身值，回复（含流式）返回前还原真实值；应用保留 OpenAI 或 Anthropic SDK，仅改 base_url 与 key。提供者 key 留在代理侧，客户端只持虚拟 key；无法脱敏的请求默认不发送（FAIL_CLOSED）。人名需另配本地 ONNX 模型或自建人名检测服务才替换；README 明确说明检测不完备，并列出多条已知限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 请求出网前可逆脱敏，回复前还原（支持流式）
- LiteLLM guardrail、Open WebUI、Kubernetes Helm、MCP 网关、Envoy ext_proc 等多种接入路径
- 默认 FAIL_CLOSED：无法脱敏的请求不发送
- 附带 pii-leak-benchmark 泄漏检测工具与延迟基准脚本

## 适用场景

- 让应用在调用 LLM 时不把客户邮箱、卡号、API key 送出本机网络
- 为已有 LiteLLM / Open WebUI / n8n 部署加一层出站脱敏
- 面向 SOC 2、HIPAA、GDPR 等合规要求整理技术控制证据
- 多副本部署时用 Redis 共享会话 vault 保证还原一致

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L21: LLM-Shield-Proxy is a self-hosted, Apache 2.0 HTTP proxy. It replaces the card numbers, emails,
> L139: |LiteLLM guardrail (LiteLLM 1.106.0 or later)|Tested with the real client in CI|

## 星数曲线

```mermaid
xychart-beta
    title "ninadphalak/LLM-Shield-Proxy 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-28", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-25"]
    y-axis "stars" 18 --> 23
    line [19, 20, 19, 20, 21, 22, 22]
```

2026-11-26 19 → 2026-12-25 22（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `87d3cfd91538` · [字段定义](../../DATASET.md)*
