# teydra/OpenAutark

⭐ 59 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/teydra/OpenAutark) · [官网](https://openautark.com) · 个人维护

**本地运行的开源 AI 团队应用：管理 agent 分派并行任务**

在用户 PC 上运行的桌面应用（Electron，TypeScript），用户给出目标后由 manager 将工作分派给可并行研究的 specialist agents，agents 可在授权下浏览网页、打开应用和处理文件，并支持定时任务、任务归属查看、聊天干预与实时通话。以本地 API 暴露聊天、任务与记忆，供脚本或自建应用读写与启动工作。提供 Windows/macOS/Linux 安装包与 Android/iPhone 配套客户端，支持接入 Codex、Claude Code、自有 API key 或本地模型。Secure mode 于当前版本提供，尚未经外部审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- manager 向 specialist agents 并行分派研究、起草与评审任务
- 授权后 agents 可操作本地应用、文件与浏览器，支持定时例程
- 开放本地 API：读取/启动聊天、任务与记忆，无需额外服务
- 两种安全模式：Trust AI 全权模式与逐能力开关的 Secure mode

## 适用场景

- 给一个目标（如产品发布），让 agent 团队并行完成研究、写作与汇报
- 定时让 agent 团队自动执行例行工作
- 通过脚本或自建应用调用本地 API 驱动 agent 团队
- 用 Android/iPhone 手机远程配对并控制 PC 上的 agent 团队

## 场景标签

`多智能体` `AI 助手` `GUI 自动化` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Give a goal to an AI team on your own PC. Your manager hands work to specialists and reports back in chat.**
> L14: **Free and open source (Apache-2.0).** No Autark subscription. Use your ChatGPT plan through Codex, a paid Claude p
> L25: This repository is Autark's public home: the source code of the desktop app, the Android app, the website and the

## 星数曲线

```mermaid
xychart-beta
    title "teydra/OpenAutark 星数(近 10 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 41 --> 60
    line [42, 43, 44, 43, 53, 56, 57, 58, 59, 59]
```

2026-11-30 42 → 2026-12-19 59（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `dda2fac556b0` · [字段定义](../../DATASET.md)*
