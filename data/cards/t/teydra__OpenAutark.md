# teydra/OpenAutark

⭐ 62 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/teydra/OpenAutark) · [官网](https://openautark.com) · 组织维护

**本地运行的 AI 团队桌面应用：管理者分派专家 agent 并行完成任务**

开源桌面应用（Electron，TypeScript），用户给出目标后由一个管理者 agent 将工作分派给多个专家 agent，可并行研究、起草、审查并汇总结果；经用户许可后 agent 可浏览网页、打开应用和操作本机文件，支持定时任务与实时通话。通过 Codex 使用 ChatGPT 订阅、经 Claude Code 使用 Claude 订阅、自有 API key 或本地模型驱动。提供 Windows 安装包、macOS DMG、Linux AppImage/deb、Android APK 与 iPhone Web 应用，内置公开技能库与本地 API，计划推出付费 Enterprise 版。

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

- 管理者分派专家 agent 并行工作并汇报结果
- agent 经许可后可操作本机应用、文件与浏览器
- 本地 API 暴露聊天、任务与记忆，可脚本调用
- Trust AI / Secure 两种安全模式，按能力开关控制权限

## 适用场景

- 给一个目标让 AI 团队并行完成研究与起草
- 让 agent 在本机上代为操作应用和处理文件
- 设置定时例程让团队在 PC 开机时自动执行
- 用手机配对远程查看和指挥 PC 上的任务

## 场景标签

`多智能体` `GUI 自动化` `AI 助手` `工作流自动化` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Give a goal to an AI team on your own PC. Your manager hands work to specialists and reports back in chat.**
> L10: - **Hand off real work.** With your permission, agents can browse the web, open apps and work with files on your PC
> L14: **Free and open source (Apache-2.0).** No Autark subscription. Use your ChatGPT plan through Codex, a paid Claude p

## 星数曲线

```mermaid
xychart-beta
    title "teydra/OpenAutark 星数(近 12 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 40 --> 64
    line [42, 43, 44, 43, 53, 56, 57, 58, 59, 61, 62, 62]
```

2026-11-30 42 → 2026-12-25 62（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `5fcfb3a5c2f1` · [字段定义](../../DATASET.md)*
