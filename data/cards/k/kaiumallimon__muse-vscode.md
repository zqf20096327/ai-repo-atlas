# kaiumallimon/muse-vscode

⭐ 4 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/kaiumallimon/muse-vscode) · [官网](https://muse.ai) · 个人维护

**让 Muse agent 安全访问 VS Code 工作区的桥接扩展**

VS Code 扩展，把外部 Muse agent 接入当前编辑器：提供实时工作区读取（文件、未保存缓冲区、诊断、光标选择、git 状态）与审批制动作（终端命令、diff 确认的文件写入）。本机 HTTP 服务仅绑定 127.0.0.1，经 Tailscale Serve 在私有网络内暴露，设备加入需用户批准，请求用 SecretStorage 中的 bearer token 认证。扩展未上架 Marketplace，从 GitHub Releases 下载 .vsix 安装，或用 Node.js 18+ 自行打包。Autopilot 默认关闭，开启后有审计日志与快照回滚，且 git commit/push 与机密文件始终排除。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 审批制工具集：8 个只读工具 + 5 个需弹窗批准的写/终端工具
- 未保存缓冲区实时可见，选中代码可作为 agent 上下文
- Tailscale 私有网络暴露 + 设备批准 + bearer token 三层访问控制
- Autopilot 分级预批准，带审计日志与写前快照回滚

## 适用场景

- 让个人 Muse agent 直接在编辑器里读代码、跑测试、改文件
- 在不上传代码的前提下远程使用自己的 AI 助手
- 需要每次写入都有 diff 确认与撤销快照的 agent 工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: Muse VS Code connects your personal Muse agent to your live editor: open files, unsaved buffers, diagnostics, git s
> L41: - **`run_terminal`** — Muse runs commands in your workspace root (tests, builds, git) only after a modal shows you 
> L183: |`run_terminal`|**approval**|Run a shell command in the workspace root; modal approval, timeout, exit code + stdou

## 星数曲线

```mermaid
xychart-beta
    title "kaiumallimon/muse-vscode 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `2c923b0ccd23` · [字段定义](../../DATASET.md)*
