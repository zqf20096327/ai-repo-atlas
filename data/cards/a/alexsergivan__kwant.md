# alexsergivan/kwant

⭐ 723 · Rust · AGPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/alexsergivan/kwant) · [官网](https://kwant.si) · 个人维护

**自托管的 AI 机器人团队应用：多 bot 协作、审批与例行任务**

以单个 Rust 二进制（内嵌 React 网页应用）交付的自托管多机器人协作平台：多个各具角色与模型的 bot 通过 @mention 交接工作，任务以卡片形式出现在 Mission board 上，仅当系统亲自运行校验后才标记 Verified。支持按空间隔离 bot/账号/审批规则，多个引擎账号可设优先级与用尽后自动切换，风险步骤（git push、网络调用、支付）弹出审批卡。提供 macOS/Linux/Windows 桌面应用、服务器二进制与 Docker 部署，无遥测、AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制自托管，无遥测、无注册，AGPL-3.0 开源
- 多 bot @mention 交接，任务需系统亲自校验才标记 Verified
- 支持 Claude/Codex/Grok CLI 账号与 Anthropic/OpenAI/xAI API key，多账号优先级与用尽回退
- 风险步骤与支付操作强制审批，支持定时例行任务与自动化发现

## 适用场景

- 在个人笔记本或服务器上运行自己的多 bot 协作团队
- 为开发流程配置代码审查、测试与部署前的审批闸门
- 定时执行巡检、报告生成等例行任务并汇总到收件箱

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A team of AI bots on your laptop or server. The lead bot hands work to the others, risky steps wait for your OK, an
> L38: kwant gives you a team of bots that share chats, hand work to each other with an @mention and get it done on their 
> L49: - **Every account you have.** Several accounts per engine: Claude, Codex or Grok CLI logins, Anthropic, OpenAI or x

## 星数曲线

```mermaid
xychart-beta
    title "alexsergivan/kwant 星数(近 24 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 677 --> 727
    line [699, 682, 681, 683, 691, 701, 710, 711, 721, 699, 702, 700, 699, 703, 704, 708, 710, 714, 715, 717, 715, 717, 718, 723]
```

2026-11-19 699 → 2026-12-18 723（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `355f0a31be98` · [字段定义](../../DATASET.md)*
