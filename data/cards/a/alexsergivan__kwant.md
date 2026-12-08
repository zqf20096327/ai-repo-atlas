# alexsergivan/kwant

⭐ 710 · Rust · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/alexsergivan/kwant) · [官网](https://kwant.si) · 个人维护

**自托管的 AI 机器人团队应用：多账号协作、任务核验与审批**

单个 Rust 二进制（内嵌 React Web 应用，约 40 MB），在本地或服务器运行多个 AI 机器人：机器人以 @mention 互相交接工作，任务在 Mission 看板上以卡片呈现，只有 kwant 自己运行检查通过才标记为 Verified。支持按空间隔离机器人与账号，账号可配置优先级与耗尽后自动切换。审批机制对 git push、网络调用、付款等风险步骤弹卡确认，付款步骤始终询问。提供 macOS/Linux/Windows 桌面应用、服务器二进制与 Docker 部署。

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

- 机器人团队 @mention 交接工作，任务仅在实际检查通过后标记 Verified 并保留凭据
- 每引擎多账号管理（CLI 登录、API key、自建兼容服务），用量耗尽自动切换并设优先级
- 分级审批：风险步骤弹卡确认，付款命令在所有模式下始终询问
- 定时例程、自主跟进、Inbox 收件箱与未完成事项检测（IMAP/GitHub 只读接入）

## 适用场景

- 在个人电脑或服务器上自托管一组分工协作的 AI 机器人
- 让机器人执行代码修改、部署等操作时保留人工审批关口
- 用定时例程让机器人每天自动执行巡检并汇报结果
- 把已有的 Claude/Codex/Grok 账号或 API key 汇总为可切换的账号池

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L38: kwant gives you a team of bots that share chats, hand work to each other with an @mention and get it done on their 
> L45: - **"Done" means checked.** The Mission board turns work into cards, one per hand-off. A card turns **Verified** on
> L49: - **Every account you have.** Several accounts per engine: Claude, Codex or Grok CLI logins, Anthropic, OpenAI or x

## 星数曲线

```mermaid
xychart-beta
    title "alexsergivan/kwant 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 325 --> 757
    line [361, 454, 494, 540, 522, 556, 594, 652, 692, 699, 682, 681, 683, 691, 701, 710, 711, 721, 699, 702, 700, 699, 703, 704, 708, 710, 710]
```

2026-11-08 361 → 2026-12-08 710（+349）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `92845688f2b2` · [字段定义](../../DATASET.md)*
