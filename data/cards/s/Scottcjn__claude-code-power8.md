# Scottcjn/claude-code-power8

⭐ 85 · Shell · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/Scottcjn/claude-code-power8) · [官网](https://rustchain.org) · 个人维护

**在 IBM POWER8/9 ppc64le Linux 上安装运行 Claude Code CLI 的移植方案**

为 IBM POWER（ppc64le）平台提供 Anthropic Claude Code CLI 的可用安装：通过锁定最后一个纯 JavaScript 版本 v2.1.112 在自建/官方 Node.js 上运行，并提供免 root、免 npm 的自包含安装脚本（下载官方 Node.js ppc64le 构建、sha256 校验）与预编译 ripgrep。README 说明 v2.1.113 起上游改为不含 ppc64le 的 SEA 单文件二进制，版本天花板为 v2.1.112，并给出 qemu 模拟与二进制逆向的验证记录。面向在 POWER 硬件上开发、需要驱动该 CLI 的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 锁定 v2.1.112 纯 JS 版本，在 POWER8/POWER9 上验证可运行
- install-cc.sh 自包含安装器：免 root、免 npm、sha256 校验
- 提供 ppc64le 预编译 ripgrep（供 Grep/Glob 工具使用）
- 记录 qemu-user 模拟失败原因与逆向分析证据

## 适用场景

- 在 IBM Power 服务器或 IBM Cloud Power VS 上直接使用 Claude Code CLI
- 为离线 POWER 环境准备可缓存的安装包
- 在 POWER 硬件上评估上游 SEA 版本迁移的影响

## 场景标签

 · 领域:开发者工具/平台移植

## 证据(README 行号)

> L10: # Claude Code for IBM POWER (POWER8 / POWER9, ppc64le)
> L14: A working install of Anthropic's Claude Code CLI for IBM POWER ppc64le Linux. Verified on an IBM Power System S824 
> L32: **v2.1.112 is the last pure-JavaScript release** — its `cli.js` is a plain Node.js script that runs on any architec

## 星数曲线

```mermaid
xychart-beta
    title "Scottcjn/claude-code-power8 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-27", "2026-11-28", "2026-12-06", "2026-12-19", "2026-12-20"]
    y-axis "stars" 84 --> 88
    line [87, 86, 85, 86, 85, 85]
```

2026-11-21 87 → 2026-12-20 85（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `eeda10931ba9` · [字段定义](../../DATASET.md)*
