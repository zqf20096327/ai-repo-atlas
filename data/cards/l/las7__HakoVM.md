# las7/HakoVM

⭐ 29 · Swift · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/las7/HakoVM) · 个人维护

**macOS 上面向 AI agent 的 microVM 沙箱：一次性隔离执行不可信程序**

基于 Apple Containerization 框架的 Swift 单二进制运行时，在 macOS 上以约 300 ms 从任意 OCI 镜像启动硬件隔离的 Linux microVM，单条命令执行约 10 ms 后销毁；无守护进程、无需 root，默认无网卡离线。提供 CLI、MCP server、Claude Code hook 与 Python 客户端四种接入方式，支持 commit 层叠快照与 virtiofs 只读挂载。要求 Apple Silicon 与 macOS 26+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 300 ms 启动一次性 microVM，单命令执行约 10 ms
- guest 默认无网络卡，可 --network 临时安装后 commit 成离线快照
- MCP、Claude Code hook、Python Gymnasium 环境、CLI 四种接入方式
- 对挂载目录做防护：运行后清除逃逸链接并恢复 git hooks/agent 设置等文件

## 适用场景

- 给 coding agent 一个隔离 shell，让它跑 Bash 而不碰我的 Mac
- RL 训练中每个 episode 用全新 VM，防止策略改测试或伪造输出
- 打开不可信文件或运行网上的安装脚本，事后销毁

## 场景标签

 · 领域:安全隔离/agent 基础设施

## 证据(README 行号)

> L3:  Firecracker-class microVMs for macOS. Built for AI agents.
> L43: HakoVM is a thin Swift runtime on Apple's open-source
> L61: Give the agent a shell that is not your Mac. Three integrations, all in

## 星数曲线

```mermaid
xychart-beta
    title "las7/HakoVM 星数(近 11 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-29", "2026-12-04", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 17 --> 30
    line [18, 19, 20, 21, 22, 23, 24, 25, 27, 29, 29]
```

2026-11-21 18 → 2026-12-20 29（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7709306ad065` · [字段定义](../../DATASET.md)*
