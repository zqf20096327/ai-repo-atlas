# xiayu1987/noobot

⭐ 197 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/xiayu1987/noobot) · 个人维护 · 中文 README

**自托管通用 AI agent 工作区，覆盖 Android/桌面/Web**

开源自托管的通用 AI agent 工作区：给定目标后 agent 可编辑文件、运行命令并根据结果决定下一步；大任务通过 Workflow 拆分给多个 agent，Harness 负责规划与结果核对。支持多 provider 模型路由与按技能覆盖默认模型、MCP 服务器连接、Docker 沙箱或主机两种执行隔离模式、浏览器自动化，以及用 Three.js 渲染 LLM 编排的 GLB 角色动画。分发形态包括 Android APK（内置 Ubuntu 与 Node.js）、Windows/macOS 安装包与源码部署，界面支持中英文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 provider 模型路由，默认模型可按技能覆盖，适配模型家族并支持流式、工具调用与多模态输入
- Workflow 插件拆分任务给多 agent，Harness 负责规划、指导与审查
- sandbox（Docker）与 host 两种执行隔离模式，MCP 服务器与数据库/终端/邮件连接器
- Android 端独立运行：APK 内置 Node.js 与 Ubuntu，无需单独服务器

## 适用场景

- 在 Android 手机上本地运行 AI agent 完成文件与命令任务
- 自托管多 agent 工作区处理长时任务并实时监控执行
- 用自然语言指挥 GLB 角色生成并调整 3D 动画场景

## 场景标签

`多智能体` `浏览器自动化` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L5: Noobot is an open-source, self-hosted workspace for general-purpose AI agents. Run it on your desktop, host it on yo
> L17: Give Noobot a goal. It can edit files, run commands, and use the results to decide what to do next. For larger task
> L96: - `MODEL` Choose models from multiple providers and override the default per skill. Noobot adapts requests to the m

## 星数曲线

```mermaid
xychart-beta
    title "xiayu1987/noobot 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-14", "2026-12-24", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 194 --> 199
    line [198, 196, 195, 197, 198, 197, 197]
```

2026-12-04 198 → 2027-01-02 197（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `39b3c8cf3e2d` · [字段定义](../../DATASET.md)*
