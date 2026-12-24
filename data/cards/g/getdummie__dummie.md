# getdummie/dummie

⭐ 11 · Go · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/getdummie/dummie) · [官网](https://dummie.dev) · 组织维护

**自托管 microVM 沙箱：隔离运行不可信与 AI 生成代码**

由 Zerodha Tech 开发的自托管 microVM 沙箱平台，为不可信代码和 AI 生成代码提供云上隔离运行环境。每台机器拥有独立内核、文件系统与网络栈，硬件边界隔离；默认拒绝出站流量并记录日志，Suricata 监控流量；凭据由宿主注入不进入 VM，并按 provider 记录 LLM token 用量与成本。控制面为 Go 单二进制，支持 SSH/网页/浏览器桌面访问、REST API 与 Python SDK，采用 AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- microVM 隔离：每机独立内核/文件系统/网络栈，硬件边界
- 默认拒绝出站，域名+端口白名单，Suricata 流量监控
- 密钥不出 VM：GitHub/GitLab 克隆与 OpenAI/Anthropic 调用由宿主注入凭据
- 按 provider 加密存密并记录每次请求的 token 用量与成本

## 适用场景

- 安全运行 AI 生成的代码片段
- 给不受信任的第三方代码提供一次性隔离环境
- 自托管云端开发/工作区（SSH、网页终端、浏览器桌面）

## 场景标签

 · 领域:开发工具/安全沙箱

## 证据(README 行号)

> L9:  Self-hosted microVM sandboxes for untrusted and AI-generated code.
> L41:  OpenAI or Anthropic from inside a machine. The host adds the credential on

## 星数曲线

```mermaid
xychart-beta
    title "getdummie/dummie 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-24"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-13 11 → 2026-12-24 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `c51c212af0a4` · [字段定义](../../DATASET.md)*
