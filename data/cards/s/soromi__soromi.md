# soromi/soromi

⭐ 36 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/soromi/soromi) · [官网](https://soromi.dev) · 个人维护

**给 AI 编码 agent 的统一宿主：按项目管理终端、账号与会话**

一个桌面应用加常驻 daemon，把每个工作文件夹组织成 workspace：各带终端、agent CLI 与独立账号，可像 Slack 工作区一样切换；关闭窗口后 agent 继续运行，重新打开可恢复会话。内置账号隔离（各 agent 指向独立配置目录）、基于 hook 事件的完成/权限提醒、文件夹范围限定、技能侧边栏、文件树预览，以及经 XChaCha20-Poly1305 端到端加密中继的远程访问（手机客户端开发中）。提供 macOS 安装包、Linux deb/rpm，daemon 可单独装在 Linux 服务器；源码开发需 Node 22+、pnpm 10 与 Rust。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- daemon 常驻持有 PTY 与会话状态，UI 仅为无状态 viewport
- 按 provider 插件化管理 Claude Code / Codex / Grok Build CLI，支持账号隔离与事件钩子
- 设备配对的端到端加密远程访问，无入站端口，中继可用自有 Cloudflare Worker
- workspace 可导出为文件分享，通知与防休眠等陪伴功能

## 适用场景

- 在多个项目间切换并保持各 agent 会话不中断
- 让工作/个人/客户账号在各自 agent 中互不混淆
- 通过手机或另一台设备接续查看并操作远程 agent 终端

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L164: A provider is a coding-agent CLI Soromi can run, isolate per account, and listen to. Adding one
> L204: Soromi is one idea repeated everywhere: **the daemon is the product, and every UI is just a

## 星数曲线

```mermaid
xychart-beta
    title "soromi/soromi 星数(近 4 点)"
    x-axis ["2026-11-11", "2026-11-15", "2026-12-09", "2026-12-10"]
    y-axis "stars" 33 --> 37
    line [34, 35, 36, 36]
```

2026-11-11 34 → 2026-12-10 36（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `faf60c3e5f05` · [字段定义](../../DATASET.md)*
