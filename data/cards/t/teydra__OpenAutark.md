# teydra/OpenAutark

⭐ 59 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/teydra/OpenAutark) · [官网](https://openautark.com) · 组织维护

**在个人电脑上运行 AI 代理团队的桌面应用**

Electron 桌面应用（含 Android 瘦客户端）：由一个 manager 代理规划目标、雇用 specialist 代理、分发任务并回传结果，附代理聊天、任务与日历视图、内嵌浏览器。模型接入走用户已有的 Claude Code/Codex 订阅、API key 或本地模型服务。安全上分 Trust AI 与 Secure 两种模式，能力关闭在运行时层而非提示词层；支持 Windows/macOS/Linux 安装包与 Android APK，iPhone 经 PC 提供的 web app 接入。Secure mode 声明尚未经外部审计。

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

- manager 雇用并调度 specialist 代理的多代理架构
- Trust AI / Secure 双模式，能力开关由运行时强制执行
- 支持 Claude Code/Codex 订阅、API key 与本地模型服务接入
- 跨设备：Android 客户端、自托管 meeting server、SHA-256 校验与签名发布

## 适用场景

- 给 manager 一个目标，让代理团队自动拆解执行并汇报
- 在本地 PC 上用已有模型订阅跑多代理任务
- 通过手机远程查看和接入 PC 上的代理团队

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Open-source desktop app that runs a team of AI agents on your own PC: a manager agent hires specialists, hands out
> L13: **Autark** is a desktop app that runs a small AI company for you: a personal manager as your right hand, teams of a
> L15: work through the AI plans you already have (Claude Code, Codex and others), API keys or local model servers. Everyt

## 星数曲线

```mermaid
xychart-beta
    title "teydra/OpenAutark 星数(近 9 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 41 --> 60
    line [42, 43, 44, 43, 53, 56, 57, 58, 59]
```

2026-11-30 42 → 2026-12-18 59（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `cf9204e39f1f` · [字段定义](../../DATASET.md)*
