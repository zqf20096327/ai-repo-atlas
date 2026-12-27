# teydra/OpenAutark

⭐ 64 · TypeScript · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/teydra/OpenAutark) · [官网](https://openautark.com) · 个人维护

**本地运行的开源 AI 团队应用：管理者将目标分派给并行专家 agent**

基于 Electron 的桌面应用（另含 Android/iPhone 伴侣应用与自托管 meeting server）：用户给一个目标，manager agent 将工作分派给并行协作的 specialist agent，agent 可在用户许可下浏览网页、操作应用与文件、定时执行例程，并在聊天或实时通话中汇报。接入方式包括通过 Codex 使用 ChatGPT 计划、通过 Claude Code 使用 Claude 计划、自有 API key 或本地模型。提供 Windows/macOS/Linux 安装包与本地开放 API，Secure/Trust AI 两种安全模式。计划中的企业版在其之上，本仓库保持 Apache-2.0 免费。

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

- 多 agent 并行分工：研究、起草、评审后合并结果
- 经用户许可操作本机：浏览网页、打开应用、处理文件、定时例程
- 通过本地开放 API 读写聊天、任务与记忆，可被脚本或自有应用驱动
- Windows/macOS/Linux 安装包 + SHA-256 校验 + 应用内更新

## 适用场景

- 给一个目标让 agent 团队并行完成产品发布等多步任务
- 让 agent 在本机代为执行网页调研、文件处理与应用操作
- 设定定时例程让团队在 PC 开机时自动接手
- 通过脚本调用本地 API 驱动或监听 agent 团队

## 场景标签

`多智能体` `GUI 自动化` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Give a goal to an AI team on your own PC. Your manager hands work to specialists and reports back in chat.**
> L9: - **Work in parallel.** Agents can research, draft and review different parts of a job at the same time, then combin
> L14: **Free and open source (Apache-2.0).** No Autark subscription. Use your ChatGPT plan through Codex, a paid Claude p

## 星数曲线

```mermaid
xychart-beta
    title "teydra/OpenAutark 星数(近 13 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 40 --> 66
    line [42, 43, 44, 43, 53, 56, 57, 58, 59, 61, 62, 64, 64]
```

2026-11-30 42 → 2026-12-27 64（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `1bb47279febf` · [字段定义](../../DATASET.md)*
