# ProwlrBot/CyberBox

⭐ 19 · Python · Apache-2.0 · 推送 2026-11-15 · [GitHub](https://github.com/ProwlrBot/CyberBox) · [官网](https://prowlrbot.com) · 个人维护

**本地 Docker 安全研究工作站：集成工具、浏览器实验与模型调用**

CyberBox 将浏览器、终端、notebook、code-server、安全工具和一个控制平面整合在单一本地 Docker 界面中，面向 bug bounty、Web 评估与实验工作，强调范围（scope）与证据可见。附带 Caido 插件 Prowlr、命令行管道 prowl、插件管理器 csbx，以及 invoke-claude/invoke-ollama 两个模型调用适配器。Browser Hunt 提供攻击/受害双角色持久浏览器会话，代理导航操作经 scope、暂停与审批检查；证据支持分级脱敏。镜像经 SBOM、签名与 cosign 验证。当前定位为单用户本地工作站，多用户隔离尚未声明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一键启动的本地 Docker 工作站：浏览器、终端、notebook、code-server 与控制平面
- Browser Hunt 双角色持久浏览器会话，agent 操作经 scope/暂停/审批代理检查
- invoke-claude 与 invoke-ollama 命令行适配器，支持托管与本地模型
- 发布镜像带 SBOM、provenance 与 cosign 签名验证流程

## 适用场景

- 搭建带范围控制与证据导出的本地渗透测试/漏洞赏金实验环境
- 在登录状态保留的场景下做授权边界（Browser Hunt）测试
- 用 csbx 管理可选安全工具与插件市场

## 场景标签

`网络安全` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: CyberBox puts a browser, terminal, notebooks, code-server, security tools, and a
> L20: - **invoke-claude** and **invoke-ollama**, matching command-line adapters for
> L82: scope, approvals, activity, and one-step Claude or Ollama runs. Evidence

## 星数曲线

```mermaid
xychart-beta
    title "ProwlrBot/CyberBox 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-06", "2026-12-19", "2026-12-24"]
    y-axis "stars" 17 --> 20
    line [19, 18, 19, 19]
```

2026-11-25 19 → 2026-12-24 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `b62f9a5ff28d` · [字段定义](../../DATASET.md)*
