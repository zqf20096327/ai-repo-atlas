# Iploop/proxyclaw

⭐ 13 · Python · MIT · 推送 2026-11-03 · [GitHub](https://github.com/Iploop/proxyclaw) · [官网](https://proxyclaw.ai) · 组织维护

**面向 Python 代理脚本与 agent 的住宅代理 SDK**

IPLoop 住宅代理服务的 Python SDK 与 bash CLI：提供国家/州/城市级出口选择、粘性会话、同步/异步与 HTTP/SOCKS5 请求方式，池规模声明为 175M+ IP、覆盖 195+ 国家。使用需在官网注册、获取账号 API key 与独立代理凭据并购买带宽。README 明确边界：连接成功不代表绕过反爬、验证码处理或 JS 渲染，城市级定位精度未认证，ASN 定向暂不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Python SDK 支持 sync/async/sticky 请求与国家/州/城市选择器
- HTTP/SOCKS5 协议与粘性会话
- Agent CLI 基于 Python 3/bash/curl，凭据经 stdin 传递
- V2 显式凭据认证，旧 key-only 集成保留兼容

## 适用场景

- 为网页抓取脚本配置住宅出口 IP 与粘性会话
- 按国家/州/城市定向发起代理请求
- 给 agent 流程提供经 curl 调用的代理取数命令行

## 场景标签

 · 领域:网络基础设施/代理服务

## 证据(README 行号)

> L19: ## Python SDK
> L36: ## Agent CLI (this repository)

## 星数曲线

```mermaid
xychart-beta
    title "Iploop/proxyclaw 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-17", "2026-12-18", "2027-01-02"]
    y-axis "stars" 11 --> 14
    line [13, 12, 13, 13]
```

2026-12-03 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `caf166d3db49` · [字段定义](../../DATASET.md)*
