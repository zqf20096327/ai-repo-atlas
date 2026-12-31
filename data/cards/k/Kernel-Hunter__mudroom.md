# Kernel-Hunter/mudroom

⭐ 28 · Swift · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Kernel-Hunter/mudroom) · [官网](https://kernel-hunter.github.io/mudroom/) · 个人维护 · 中文 README

**在沙盒克隆中运行编码 agent，像 PR 一样审查其改动**

Mudroom 将 Claude Code、Codex、Gemini CLI、opencode、Aider 等编码 agent 运行在项目副本上：macOS 使用 Apple container 启动的 Linux micro-VM，Linux/Windows CLI 使用 Docker 或 Podman。默认锁定网络，仅允许代理放行的 API 主机；.env、密钥等文件默认排除在副本外。agent 完成后按 pull request 方式审查 diff，按文件或 hunk 选择性应用，可一步撤销，并有每 5 分钟快照时间线。README 标注为早期原型，预期有破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个会话一个轻量 Linux VM（Apple container / Docker / Podman，支持 gVisor、Kata）
- 网络默认锁定，代理放行名单制，并记录每个连接日志
- 按文件或 hunk 选择性应用改动，支持一步撤销与快照时间线
- .env、SSH 密钥、.netrc 等默认排除在 agent 副本外

## 适用场景

- 在沙盒中放心运行权限提示关闭的编码 agent
- 像审查 PR 一样挑选并应用 agent 产生的代码改动
- 限制 agent 运行时只能访问指定的 API 主机

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L14: **Mudroom** runs coding agents like Claude Code, Codex, Gemini CLI, opencode
> L240: Coding agents work best with permission prompts turned off, and that means

## 星数曲线

```mermaid
xychart-beta
    title "Kernel-Hunter/mudroom 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-14", "2026-12-16", "2026-12-23", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 21 --> 29
    line [22, 23, 24, 25, 26, 28, 28]
```

2026-12-02 22 → 2026-12-31 28（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `eb745624f5cc` · [字段定义](../../DATASET.md)*
