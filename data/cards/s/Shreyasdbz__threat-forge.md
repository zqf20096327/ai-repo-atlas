# Shreyasdbz/threat-forge

⭐ 18 · TypeScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/Shreyasdbz/threat-forge) · [官网](https://www.threatforge.dev) · 个人维护

**为开发者提供画布式威胁建模与 AI 辅助 STRIDE 分析**

开源威胁建模工具，提供浏览器与 macOS/Windows/Linux 桌面两种形态。核心机制：模型保存为可 git diff 的单一 YAML（.thf）文件，画布支持绘制数据流、信任边界与架构分组，可导入 Microsoft TMT 的 .tm7 文件。内置本地 STRIDE 分析与引导式访谈，无需账号或 AI key；接入 Anthropic/OpenAI API key 后可获得 AI 辅助的批量编辑提议，经审阅后作为可撤销的一次性变更应用。桌面端与本地 MCP server 共享 Rust 文档引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- .thf 单一 YAML 文件格式，可读、可 git diff、可移植
- 本地 STRIDE 分析与引导式访谈，无需 AI provider
- 接入 API key 后 AI 直连 provider，编辑提议审阅后一次性应用
- 提供本地 MCP server，可连接 Claude Code 或 Codex agent

## 适用场景

- 为云微服务架构绘制威胁模型并维护版本化演进
- 在离线或无 AI key 环境下运行 STRIDE 分析
- 将威胁模型纳入 Git 流程进行评审与协作
- 导入现有 Microsoft TMT .tm7 文件继续建模

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L17: The familiar routine: drag boxes around, export a report, and never open it again. ThreatForge keeps the model in a
> L23: Run STRIDE or use the guided interview without contacting an AI provider. STRIDE can flag routine problems you were
> L25: If you want help from AI, bring an Anthropic or OpenAI API key. The app offers Claude Opus 4.8, Sonnet 5, and Haiku

## 星数曲线

```mermaid
xychart-beta
    title "Shreyasdbz/threat-forge 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-11-22", "2026-12-12"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-11-13 17 → 2026-12-12 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `3d9db5abf2a0` · [字段定义](../../DATASET.md)*
