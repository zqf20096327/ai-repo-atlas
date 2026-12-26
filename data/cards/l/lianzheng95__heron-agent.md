# lianzheng95/heron-agent

⭐ 12 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/lianzheng95/heron-agent) · 个人维护 · 中文 README

**本地常驻个人 AI Agent 框架：盯信息源、出日报、记住你**

本地优先、7×24 常驻的个人 AI Agent 开源框架：常驻编排器响应对话与派发任务，监控/定时/一次性任务交由隔离的短生命周期 Worker 执行；内置 46 个插件（邮箱、飞书、钉钉、GitHub、Obsidian、arXiv 等）与 95 个工具，产出沉淀为日报/周报。核心机制包括 4 层 Memory RSI 自进化记忆、全链路血缘溯源、单机 SQLite 存储、本地密钥隔离与外发前人工审批。安装需 Node.js ≥ 24，通过 git clone 后 npm 安装启动，支持 daemon 守护进程与 Electron 桌面版（未签名）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 控制面与任务面解耦：常驻编排 + 每任务独立短生命周期 Worker
- 46 个热插拔插件 / 95 个工具，界面内启停与连接测试
- 4 层 Memory RSI：规则匹配 + 双语语义检索、去重纠错、遗忘与权重调优
- 全链路溯源（对话→任务→简报→收藏）与本地隐私防护（SSRF 防护、预算守卫、人工审批）

## 适用场景

- 长期监控 arXiv 论文或 GitHub Release 并自动生成中文摘要简报
- 每日定时汇总通勤路况、邮箱与待办清单生成晨报
- 派发一次性调研任务，后台读网页提炼要点
- 本地保存个人偏好与画像，让 Agent 越用越贴合个人习惯

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L25: **Heron** 是一个 **本地优先（Local-First）、7×24 常驻运行（Always-On）** 的个人 AI Agent 开源框架。
> L100: 2. 在左侧栏 **系统 → 设置** 中填写你的模型 API Key（支持 DeepSeek 与 Anthropic；也可先开启「演示模式」零成本体验）。

## 星数曲线

```mermaid
xychart-beta
    title "lianzheng95/heron-agent 星数(近 7 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-09", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-26"]
    y-axis "stars" 4 --> 13
    line [5, 6, 9, 10, 11, 12, 12]
```

2026-12-05 5 → 2026-12-26 12（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `6b4e1389167a` · [字段定义](../../DATASET.md)*
