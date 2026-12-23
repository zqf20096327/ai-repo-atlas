# meshy-dev/meshy-3d-agent

⭐ 174 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/meshy-dev/meshy-3d-agent) · 组织维护

**为 agent 提供 Meshy 3D 生成与 3D 打印技能集**

驱动 Meshy CLI（npm 安装的原生二进制）与 Meshy v2 API 的一组 agent 技能（SKILL.md 指令与参考，不含运行时脚本），覆盖两个工作流：3D 生成（文本/图像/2D/动作输入、贴图、重网格、UV、绑定与动画、格式转换）与 3D 打印（白模、多色 3MF、分析修复、切片器准备）。会话中若存在 Meshy 托管 MCP 服务器工具则优先调用。要求付费 Meshy 计划，生成消耗 credits；本地打印处理无需账号。提供 Claude Code/Cursor/Codex 等主机安装方式与浏览器 OAuth 登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个技能工作流：3D 生成与 3D 打印准备，基于 Meshy CLI 与 v2 API
- 支持托管 MCP 服务器与 CLI 的自动分工（SKILL.md 内 How to run it 规则）
- 浏览器 OAuth 登录，凭据加密存储，技能不读取或打印令牌
- 仓库兼作 Cursor 插件，含内嵌预览规则

## 适用场景

- 通过 Claude Code 等对话把照片转成带贴图的 GLB 模型
- 为 3D 打印准备白模或多色 3MF 并接入切片器
- 在 agent 会话中查询余额、估算 credits 并在预算内执行生成任务

## 场景标签

 · 领域:3D 生成/AI agent 技能

## 证据(README 行号)

> L3: Meshy skills for creating digital assets and preparing 3D prints. The skills drive
> L4: **Meshy CLI 1.x** (1.1.1 or later, `meshy`), a native binary installed with npm, and the Meshy v2
> L20: Paste this into Claude Code, Codex, Cursor, OpenClaw, Hermes Agent, Meta Muse or another agent:

## 星数曲线

```mermaid
xychart-beta
    title "meshy-dev/meshy-3d-agent 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 117 --> 179
    line [122, 123, 127, 129, 133, 134, 137, 139, 142, 145, 148, 150, 153, 154, 155, 158, 161, 167, 169, 170, 171, 174, 174]
```

2026-11-24 122 → 2026-12-23 174（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `7879323432db` · [字段定义](../../DATASET.md)*
