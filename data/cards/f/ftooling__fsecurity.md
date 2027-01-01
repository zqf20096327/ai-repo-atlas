# ftooling/fsecurity

⭐ 8 · Rust · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/ftooling/fsecurity) · [官网](https://ftooling.dev/fsecurity/) · 个人维护

**为 fcode 提供授权安全审计与渗透测试的垂直包**

基于 Rust 构建的 fcode 垂直扩展包，通过 MCP server 提供十个类型化工具，覆盖白盒审计（密钥扫描、危险 sink 检查、IaC 配置检查、依赖锁文件适配）、黑盒授权探测（HTTP 头、CORS、开放重定向、TLS 证书）与证据账本（去重键、SHA-256 证据哈希、Markdown/SARIF 2.1.0/HackerOne 风格报告导出）。核心机制为 fail-closed Scope Guard：通过 scope.toml 限定域名、CIDR、URL 前缀与请求预算，默认拦截元数据与链路本地地址。提供 /hack、/bounty、/sec-audit 三种模式；仅面向已获书面授权的目标。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- fail-closed Scope Guard：scope.toml 域名/CIDR/URL 前缀白名单与 RPS 限制、请求预算
- 白盒审计覆盖 Rust/TS/Python/Go 危险 sink、Dockerfile、GitHub Actions、Terraform
- 证据账本支持确定性 Markdown、SARIF 2.1.0 与 HackerOne 风格报告导出
- 原生 MCP server：十个工具配 SHA-256 schema-lock，schema 漂移时拒绝启动

## 适用场景

- 对自有或已获授权的系统做白盒代码安全审计
- 在授权范围内进行被动优先的黑盒渗透探测
- 为漏洞赏金项目整理证据并生成人工审核用的报告草稿

## 场景标签

`网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L42: - **Native MCP server** (`fsecurity-mcp`): ten typed tools with a SHA-256
> L44: - **`fcode` plugin pack** (`plugin/fcode-plugin.toml`): `/hack`, `/bounty` and

## 星数曲线

```mermaid
xychart-beta
    title "ftooling/fsecurity 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 7 --> 11
    line [10, 9, 8, 8]
```

2026-12-26 10 → 2027-01-01 8（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `615b112243ac` · [字段定义](../../DATASET.md)*
