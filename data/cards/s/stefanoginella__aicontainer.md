# stefanoginella/aicontainer

⭐ 26 · Shell · MIT · 推送 2026-12-17 · [GitHub](https://github.com/stefanoginella/aicontainer) · [官网](https://www.npmjs.com/package/aicontainer) · 个人维护

**让 Claude Code/Codex/OpenCode 在沙箱容器内安全跑 bypass 模式**

一个沙箱化 devcontainer 与配套 CLI（aic），用于在 bypass / auto-approve 模式下运行 Claude Code、Codex、OpenCode 三种 AI 编码 CLI，可跨多个项目使用。机制包括：项目目录读写挂载而主机 home 与 ~/.ssh 不进入默认挂载、digest 固定的 Docker socket 代理默认只允许 ping/version、净化的主机 Git/工具配置种子、项目间共享登录 token 的凭据桥、启动前校验 Compose 模型、网络元数据阻断与可选出站白名单，以及一个拒绝 .env 读取等操作的 PreToolUse 钩子。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文件系统隔离：主机 home 与 ~/.ssh 默认在挂载之外
- Docker socket 代理默认无对象访问，读写访问需显式 opt-in
- 三工具共享的 PreToolUse 钩子拦截 .env 读取、curl | sh 等操作
- 支持三种 Docker 访问模式与出站网络白名单

## 适用场景

- 开启 auto-approve 使用 AI 编码 CLI 时隔离主机凭据与文件
- 在多个项目中共享一次登录而不共享会话与设置
- 为不可信仓库的 AI agent 会话提供沙箱边界

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L10: A sandboxed devcontainer for Claude Code,
> L16: or push with your `gh` token. aicontainer puts the AI behind a devcontainer
> L54:    npm install -g aicontainer

## 星数曲线

```mermaid
xychart-beta
    title "stefanoginella/aicontainer 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-12-02", "2026-12-16", "2026-12-19"]
    y-axis "stars" 22 --> 27
    line [23, 24, 26, 26]
```

2026-11-20 23 → 2026-12-19 26（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `9a751ee2ef4c` · [字段定义](../../DATASET.md)*
