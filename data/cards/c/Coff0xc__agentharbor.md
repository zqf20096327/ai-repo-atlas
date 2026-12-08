# Coff0xc/agentharbor

⭐ 4 · Go · AGPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/Coff0xc/agentharbor) · [官网](https://github.com/Coff0xc/agentharbor) · 个人维护 · 中文 README

**安全运维人员的蜜罐：诱捕 HTTP/SSH/MCP/伪 OpenAI 请求并留存加密证据**

用 Go 编写的蜜罐系统，伪装为小型内部应用：HTTP 诱饵网站、SSH 蜜罐（内置假密码与命令记录）、可选 MCP 工具与 OpenAI 兼容假 API，另有 Redis/FTP/MySQL/SMTP 低交互监听。采用 hub-node 架构（1 个 hub、最多 20 个 Linux 节点），证据以 Fernet 加密存储并支持 HMAC 签名的调查包导出；内置 Workbench 提供 ATT&CK 风格标签与来源白名单。README 明确声明它不是 AI 检测器，触发假 API 端点仅表明有请求访问诱饵。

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

- HTTP、SSH、MCP、伪 OpenAI API 四类诱饵与 Redis/FTP/MySQL/SMTP 低交互监听
- hub-node 架构（最多 20 节点），证据加密存储、调查包 HMAC 签名
- 假 OpenAI API 支持哈希密钥与预算控制，证据不存 prompt 正文
- 植入凭证跨节点关联追踪（correlation key 匹配时拼接证据链）

## 适用场景

- 在企业内网部署诱饵捕获对 Web/SSH 的未授权访问
- 追踪植入凭证在多节点间的后续使用痕迹
- 为安全事件响应导出可验证的加密调查包

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: AgentHarbor is a **honeypot**. It pretends to be a small internal app — a website, an SSH box, optional MCP tools, 
> L12: It is **not** an AI detector. A request that hits `/v1/chat/completions` only means something spoke HTTP at a decoy

## 星数曲线

```mermaid
xychart-beta
    title "Coff0xc/agentharbor 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-08"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-02 3 → 2026-12-08 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `55f6a614f330` · [字段定义](../../DATASET.md)*
