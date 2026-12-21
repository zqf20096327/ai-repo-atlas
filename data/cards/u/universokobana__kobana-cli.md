# universokobana/kobana-cli

⭐ 29 · Rust · MIT · 推送 2026-12-18 · [GitHub](https://github.com/universokobana/kobana-cli) · [官网](https://www.kobana.com.br/ia/cli) · 组织维护

**面向人类与 AI agent 的 Kobana 七款金融产品命令行客户端**

单一二进制的 CLI，封装 Kobana 七个独立 API 产品：银行网关（40+ 银行的 boleto/Pix/TED 与对账）、智能财务、自动计费、带 agent 的收件箱、催收、仪表盘与 AI 财务 agent Kadu。为人类与 AI agent 设计：结构化 JSON 输出、schema 内省、dry-run 与自动分页；聚合类 endpoint 返回总计以减少 agent 上下文占用。各产品凭证互不通用，均来自 Kobana 账户；支持 OAuth+PKCE 浏览器登录、token 环境变量与 client credentials。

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

- 一个二进制访问七个产品 API，命令格式统一为 kobana <produto> <recurso> <metodo>
- 面向 AI agent 的设计：JSON 输出、schema 内省、dry-run、自动分页
- 安装途径覆盖脚本、apt/dnf/zypper、Homebrew、WinGet、npm、Nix、预编译二进制与源码构建
- 多语言安装脚本消息（pt/en/es）与二进制签名、GitHub Artifact Attestations 校验

## 适用场景

- 在终端读取银行流水与余额、发起 Pix/TED 支付与 boleto 出票
- 让本地 AI agent 通过 token 或已存凭证调用银行与财务接口
- 管理订阅计费与催收流程，用 dry-run 预览操作
- 运行组织技能库中的 Kadu 财务 agent 任务并查看执行日志

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L6: Projetado para humanos e agentes de IA, com saída JSON estruturada, introspecção
> L39: Operações bancárias unificadas: uma única API conectada a mais de 40 bancos para
> L148: Agente de IA que executa rotinas financeiras (as Tasks) a partir do

## 星数曲线

```mermaid
xychart-beta
    title "universokobana/kobana-cli 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-12-21"]
    y-axis "stars" 15 --> 30
    line [16, 27, 29, 29]
```

2026-11-23 16 → 2026-12-21 29（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `b7e32ec1d277` · [字段定义](../../DATASET.md)*
