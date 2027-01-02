# mithraeums/hako-code

⭐ 16 · C · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/mithraeums/hako-code) · [官网](https://mithraeum.studio) · 个人维护

**单 C 文件的终端编码 Agent，支持 14 家云厂商与本地模型**

以单个 C99 文件实现的终端编码 Agent，编译后为约 900 KB 的独立二进制，仅链接 libc/pthread 并依赖 PATH 上的 curl。本地优先：自动探测已安装的 hako 本地模型（hako-sho 3B / hako-koi 7B），由自带引擎驻留运行，无需密钥；也提供 14 家云厂商接入（含 Anthropic OAuth、ChatGPT 登录、OpenRouter、GitHub Copilot 等）。工具调用逐次 [y]/[n]/[a] 审批并展示写入 diff；支持 SKILL.md 标准技能、会话恢复、多模型同会话、浏览器端 hako-studio。限制：本地模型需另行安装引擎并 hakm pull 拉取权重。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 C 文件编译为 ~900 KB 二进制，运行时仅依赖 libc/pthread/curl
- 本地模型由自带 hakm --serve 引擎驻留运行，KV 前缀持久化于磁盘
- 14 家云厂商接入：Anthropic OAuth、ChatGPT 登录、OpenRouter、GitHub Copilot 及 OpenAI 兼容别名
- 工具信任门控：逐次审批、写入前展示 diff、技能目录遵循 SKILL.md 开放标准

## 适用场景

- 在无网络或离线设备上用本地权重运行编码 Agent
- 在 FreeBSD/iPhone 模拟器等无 Node/Python 运行时的环境使用编码 Agent
- 同一会话中让多个模型协作并互听输出
- 复用已有 .claude/skills 技能目录而无需迁移配置

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  A coding agent in one C file. ~900 KB, no runtime, no package manager. Runs offline on a model you own, and on a ph
> L80: - **14 cloud providers when you want them.** Anthropic native (SSE + OAuth via Claude Pro/Max), ChatGPT sign-in (an

## 星数曲线

```mermaid
xychart-beta
    title "mithraeums/hako-code 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-21", "2027-01-02"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-03 15 → 2027-01-02 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `55f74a32daa4` · [字段定义](../../DATASET.md)*
