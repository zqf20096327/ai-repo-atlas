# universokobana/kobana-cli

⭐ 29 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/universokobana/kobana-cli) · [官网](https://www.kobana.com.br/ia/cli) · 组织维护 · 中文 README

**面向人类与 AI agent 的 Kobana 金融 API 命令行客户端**

把 Kobana 七个产品（银行网关、财务管理、自动开票、邮件收件箱、催收、仪表盘、AI agent Kadu）的 API 封装进单一二进制 CLI，覆盖出票、Pix 收付、TED 转账、对账、订阅计费等操作。面向人类与 AI agent 双重使用者：提供结构化 JSON 输出、schema 自省、dry-run 与自动分页；aggregate 端点返回总量以避免填满 agent 上下文窗口。各产品独立鉴权，token 不通用；安装覆盖脚本、apt/dnf/zypper、Homebrew、npm、Nix 与预编译二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一二进制访问 Kobana 七个产品的 API（含 40+ 银行的银行网关）
- 面向 AI agent 的设计：JSON 输出、schema 自省、dry-run、自动分页
- npm 包经 postinstall 下载二进制并校验 SHA-256，附带 Sigstore 来源证明
- OAuth + PKCE 浏览器登录与 KOBANA_<PRODUTO>_TOKEN 环境变量两种鉴权路径

## 适用场景

- 在终端直接出 boleto、收付 Pix、做 TED 转账与对账
- 让本机上的 AI agent 通过 CLI 执行财务操作脚本
- 在无浏览器的服务器或 CI 中用环境变量令牌调用 Kobana API
- 管理订阅计费与逾期催收流程

## 场景标签

 · 领域:金融/开发者工具

## 证据(README 行号)

> L6: Projetado para humanos e agentes de IA, com saída JSON estruturada, introspecção
> L39: Operações bancárias unificadas: uma única API conectada a mais de 40 bancos para
> L148: Agente de IA que executa rotinas financeiras (as Tasks) a partir do

## 星数曲线

```mermaid
xychart-beta
    title "universokobana/kobana-cli 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-12-03 29 → 2027-01-02 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `5f39948fe7c7` · [字段定义](../../DATASET.md)*
