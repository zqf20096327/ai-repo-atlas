# Joopinhontas/tokenveil-oss

⭐ 33 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/Joopinhontas/tokenveil-oss) · [官网](https://tokenveil.eu/) · 个人维护 · 中文 README

**自托管代理：发给 AI 前替换敏感值为令牌，返回后还原**

部署在企业内部的代理服务，拦截团队成员发往 AI 提供方的消息，用规则加校验和以及三个小型语言模型识别姓名、密钥、账号等敏感值并替换为令牌，AI 返回后再在本地还原真实值；同一对话内相同值对应相同令牌以保持上下文。提供团队聊天界面、面向 Claude Code 与 Codex 的网关接入脚本、企业管理页（LDAP/AD/OpenID Connect 登录、用量统计与 CSV 导出、加密存储）。检测在本机运行，无需显卡。限制：图像不检测、法语英语覆盖最好、不构成 GDPR 意义上的匿名化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 敏感值替换为令牌、AI 返回后本地还原的双向代理机制
- 规则加校验和与三个小型语言模型组合检测，本机运行无需 GPU
- 一条命令将 Claude Code / Codex 流量接入网关，含读取文件与命令输出
- 检测失败即阻断发送，无遥测、不加载第三方资源

## 适用场景

- 团队成员使用 AI 时防止姓名、密码、IBAN 等敏感值外发
- 为 Claude Code / Codex 等编码代理的流量统一加脱敏网关
- 企业统一管理 AI 提供方密钥并按人统计用量
- 内网封闭环境中配合本地模型使用

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: TokenVeil sits between your team and the AI. It finds names, secrets and account numbers in what people send, swaps
> L72: |Provider|How it connects|

## 星数曲线

```mermaid
xychart-beta
    title "Joopinhontas/tokenveil-oss 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 28 --> 34
    line [29, 32, 33, 33]
```

2026-11-27 29 → 2026-12-26 33（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9d03a3a005ef` · [字段定义](../../DATASET.md)*
