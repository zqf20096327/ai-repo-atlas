# SonnyTaylor/claude-code-portable

⭐ 10 · PowerShell · MIT · 推送 2026-05-21 · [GitHub](https://github.com/SonnyTaylor/claude-code-portable) · 个人维护

**从 USB 盘免安装运行 Claude Code 的启动器脚本集**

提供 Windows PowerShell/CMD 与 macOS/Linux 三种启动脚本：首次运行时从 Anthropic 官方分发服务器下载 Claude Code 二进制（SHA256 校验），并将其全部状态（配置、凭据、agents、rules、memory）存储在脚本所在目录，不向目录外写入任何文件。支持浏览器登录、API key 或自定义代理网关三种认证方式；默认禁用自动更新，需手动执行 update 命令。Windows 缺少 Git 时自动下载 Portable Git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免安装：下载仓库或 release 后直接运行启动脚本
- 便携化：Claude Code 全部状态存储在本地文件夹
- 三种认证：浏览器登录、API key、自定义代理网关
- SHA256 校验下载官方二进制，默认禁用自动更新

## 适用场景

- 把 Claude Code 随 U 盘携带，在多台机器间沿用同一配置
- 在无管理员权限、无法安装软件的机器上运行 Claude Code
- 通过自定义 BASE_URL 将 Claude Code 接入代理/网关

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L19: The launcher scripts download the official Claude Code binary from Anthropic's servers, then configure it to store 
> L31: **Nothing is written outside this folder.** Plug the drive into another machine and pick up where you left off.

## 星数曲线

```mermaid
xychart-beta
    title "SonnyTaylor/claude-code-portable 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-20"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-16 10 → 2026-12-20 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `054389924885` · [字段定义](../../DATASET.md)*
