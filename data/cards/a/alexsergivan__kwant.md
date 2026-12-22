# alexsergivan/kwant

⭐ 735 · Rust · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/alexsergivan/kwant) · [官网](https://kwant.si) · 个人维护

**自托管多机器人 AI 团队：单二进制运行空间、任务交接与审批**

以单个 Rust 二进制（内嵌 React web 应用）提供自托管的机器人团队运行环境：机器人以 @mention 交接工作，任务以卡片形式呈现在 Mission board，仅在 kwant 自己运行检查通过后标记 Verified；支持多空间隔离、按计划的 routines、审批卡（付款类操作始终询问）以及多 AI 账户的默认与回退顺序。提供 macOS/Linux/Windows 桌面应用、.deb/AppImage、服务器二进制与 Docker 部署，源码构建需 Rust 与 Node.js 20+。许可证为 AGPL-3.0，无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件 Rust 二进制（约 40 MB），内嵌 web 应用，无遥测、无注册
- Mission board 任务卡片仅在 kwant 自行运行检查后标记 Verified 并保留凭据
- 每个引擎可配多个账户（CLI 登录或 API key），用尽后自动切换下一个
- 风险步骤（git push、网络调用、付款等）以审批卡确认，付款始终询问

## 适用场景

- 在本地或服务器上托管一支分工协作的 AI 机器人团队
- 给机器人安排定时例行任务并集中查看待办与失败项
- 为写代码的机器人配置代码审查与生产操作审批流程

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L38: kwant gives you a team of bots that share chats, hand work to each other with an @mention and get it done on their 
> L49: - **Every account you have.** Several accounts per engine: Claude, Codex or Grok CLI logins, Anthropic, OpenAI or x

## 星数曲线

```mermaid
xychart-beta
    title "alexsergivan/kwant 星数(近 23 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 687 --> 739
    line [691, 701, 710, 711, 721, 699, 702, 700, 699, 703, 704, 708, 710, 714, 715, 717, 715, 717, 718, 723, 724, 725, 735]
```

2026-11-23 691 → 2026-12-22 735（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `0aeeb8899f91` · [字段定义](../../DATASET.md)*
