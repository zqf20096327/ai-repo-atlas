# alexsergivan/kwant

⭐ 744 · Rust · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/alexsergivan/kwant) · [官网](https://kwant.si) · 个人维护

**自托管的 AI bot 团队应用：多 bot 协作完成任务**

以单个 Rust 二进制（内嵌 React 应用）形式分发的自托管 AI bot 团队工具：多个 bot 通过 @mention 交接工作，Mission board 用卡片追踪任务，任务仅在 kwant 自身运行检查通过后标记 Verified；支持 spaces 隔离、定时 routines、审批卡（git push/付款等风险步骤需确认）与多账号故障切换。运行依赖用户已有的 Claude/Codex/Grok CLI 登录或 Anthropic/OpenAI/xAI API key。提供 Mac/Linux/Windows 桌面应用、服务器二进制与 Docker，AGPL-3.0 开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 ~50 MB Rust 二进制，内嵌 web 应用，无遥测、无注册
- 任务仅在 kwant 自行运行检查（如测试/文件检查）后标记 Verified，并保留凭证
- 每引擎多账号配置与用量耗尽后的优先级切换
- 风险步骤审批卡机制：付款命令在所有模式下强制确认

## 适用场景

- 在本地或服务器自托管一组分工协作的 AI bot
- 给危险步骤设置审批闸门后让 bot 自主跑定时任务
- 为工作/个人/家庭项目分设独立 spaces 与账号

## 场景标签

`多智能体` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A team of AI bots on your laptop or server. The lead bot hands work to the others, risky steps wait for your OK, an
> L38: kwant gives you a team of bots that share chats, hand work to each other with an @mention and get it done on their 

## 星数曲线

```mermaid
xychart-beta
    title "alexsergivan/kwant 星数(近 24 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 695 --> 746
    line [701, 710, 711, 721, 699, 702, 700, 699, 703, 704, 708, 710, 714, 715, 717, 715, 717, 718, 723, 724, 725, 735, 741, 742]
```

2026-11-25 701 → 2026-12-24 742（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `170386311102` · [字段定义](../../DATASET.md)*
