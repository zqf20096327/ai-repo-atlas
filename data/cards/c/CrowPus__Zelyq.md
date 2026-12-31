# CrowPus/Zelyq

⭐ 16 · TypeScript · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/CrowPus/Zelyq) · [官网](https://zelyq.dev) · 组织维护 · 中文 README

**开源 AI 应用构建平台：描述应用，agent 在真实工作区构建**

一个把开发流程整合到单一平台的开源产品：Apps 模块由 agent 规划并写入真实文件、运行类型检查与预览验证；Studio 用用户自备的 provider key 生成图像与视频；Agents 模块让 Claude Code、Cursor、VS Code、Gemini CLI 等 MCP 客户端接入；另有加密凭证 Vault、YAML 流水线、按环境部署与 AI DevOps 运维模块。可托管使用或自托管，支持自带模型，声明无遥测。要求 Node >= 20.12 与 pnpm >= 9，提供 Docker Compose 方式。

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

- agent 生成后自动运行项目自身 typecheck/build 并检查预览崩溃
- 每轮变更前快照、diff 与一键回滚，项目为磁盘上的纯文件
- Vault 以 AES-256-GCM 加密存储凭证，按 vault://NAME 引用使用
- 流水线可运行在自有 Linux/macOS/Windows 机器上，经 HTTPS 出站连接

## 适用场景

- 用自然语言描述并生成全栈应用（React/Next.js/FastAPI/Expo）
- 在自有服务器上自托管开发与部署平台
- 让已有 AI 编码工具通过 MCP 在受控权限下工作
- 用 AI 运维助手监控站点、部署与证书告警

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: ### The open-source developer platform: build, secure, ship and run software in one place.
> L7: Build apps with an AI agent that works like an engineer. Keep every credential in one encrypted vault.
> L32: |**Build**|**Apps**|Describe an app. An agent plans it, builds it in real files you own, and checks it before calli

## 星数曲线

```mermaid
xychart-beta
    title "CrowPus/Zelyq 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-06", "2026-12-15", "2026-12-26", "2026-12-31"]
    y-axis "stars" 10 --> 17
    line [11, 12, 14, 15, 16, 16]
```

2026-12-02 11 → 2026-12-31 16（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5fe07b905bee` · [字段定义](../../DATASET.md)*
