# steventsvik/Tellurion

⭐ 152 · Zig · MIT · 推送 2026-12-24 · [GitHub](https://github.com/steventsvik/Tellurion) · [官网](https://steventsvik.github.io/Tellurion/) · 个人维护

**为开发者集中监视和管控多个 AI 编码代理的 macOS 终端**

基于 Ghostty 的 macOS 终端分支，面向同时运行多个 AI 编码代理的开发者：侧边栏实时显示各代理状态，内置代码编辑器跟随代理读写文件，每轮变更留快照可一键撤销，权限审批可通过手机应答。九个代理报告实时状态，另有常驻代理、定时任务、代理间协作、GitHub/Linear 收件箱、ARTEX 安全测试、本地模型聊天（Ollama）等功能。要求 Apple silicon 与 macOS 13+，MIT 许可，脚本安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代理实时状态：读取/编辑/思考/等待审批均可视化，支持逐轮撤销
- 手机远程应答代理的权限请求与通知
- 与本地 Ollama 模型聊天，ARTEX 安全测试可用本地模型
- 常驻代理、定时任务、代理互相交接与评审循环

## 适用场景

- 同时开多个 Claude Code/Codex 会话并集中监视进度
- 在手机上审批代理的敏感操作
- 定时或按 GitHub 事件自动启动代理任务
- 用本地模型对自己的应用做安全测试

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L33: **Tellurion is a macOS terminal for developers who run several AI coding agents,
> L42: Everything Ghostty does still works, and your Ghostty config works as-is. This fork tracks
> L96:  Agent sidebar Live status for every agent in every tab

## 星数曲线

```mermaid
xychart-beta
    title "steventsvik/Tellurion 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-10", "2026-12-23", "2026-12-24"]
    y-axis "stars" 142 --> 153
    line [143, 144, 151, 152, 152]
```

2026-11-25 143 → 2026-12-24 152（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `1d1ac1904b4e` · [字段定义](../../DATASET.md)*
