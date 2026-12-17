# zhaoyufei122/Principal

⭐ 84 · Python · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/zhaoyufei122/Principal) · [官网](https://zhaoyufei122.github.io/Principal/docs/demo/) · 个人维护 · 中文 README

**Linux 桌面应用：把已登录的 AI CLI 组成多 agent 实验室分工协作**

Principal 是一个 Linux 桌面应用（Electron + Python 后台），把本机已登录的 AI 命令行工具（Claude Code、Codex、Gemini、Kimi、DeepSeek）组织成分工团队：秘书负责转达与派活，每个项目文件夹作为一个实验室，含 PI、执行与只读复核岗位，岗位各自选择厂商与模型。AI 互相交叉检查，每轮列出实际文件改动并可一键撤销，sudo/git push 等危险命令需用户确认。不提供模型或服务器，使用用户自己的订阅额度；当前仅支持 Linux，界面为中文，处于 v0.7.0 Alpha 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 按岗位分工的多 agent 实验室：PI、执行、只读复核，每岗位可选厂商与模型
- 另一家模型担任复核，交叉检查方案与代码
- 每轮自动对比文件实际改动，支持一键撤销与检查点
- 危险命令请示机制与操作系统级只读受保护文件夹；支持飞书/Telegram 移动端

## 适用场景

- 让多家 AI 互相检查彼此的代码和结论，省去手动复制粘贴
- 长任务（训练、评测）后台运行并自动交回结果
- 通过飞书或 Telegram 在手机上审批 AI 的危险操作
- 管理 SSH 可达的机器人和 GPU 服务器上的任务排队

## 场景标签

`多智能体` `编码 Agent` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L25: Principal 是一个 Linux 桌面应用。它把你电脑上已经登录的 AI 命令行工具（Claude Code、Codex、Gemini、Kimi、DeepSeek）组织成一个有分工的团队：**秘书**替你接话、汇报、转达，每
> L45: |**按岗位分工**|每个项目文件夹是一个实验室：PI 定方案、拆任务、验收，执行岗位干活，复核岗位只读、只给意见。每个岗位各自选厂商、模型和思考强度。|
> L108: **需要**：Linux 桌面（在 Ubuntu 24.04 上开发），uv（`curl -LsSf https://astral.sh/uv/install.sh | sh`），以及至少一个装好并登录的 AI 命令行工具。有一

## 星数曲线

```mermaid
xychart-beta
    title "zhaoyufei122/Principal 星数(近 8 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 14 --> 90
    line [20, 45, 50, 56, 62, 77, 79, 84]
```

2026-12-09 20 → 2026-12-17 84（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a5a8d021a2b1` · [字段定义](../../DATASET.md)*
