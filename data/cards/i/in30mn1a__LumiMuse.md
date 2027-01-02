# in30mn1a/LumiMuse

⭐ 32 · JavaScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/in30mn1a/LumiMuse) · 个人维护 · 中文 README

**自托管 AI 角色陪伴应用：长期记忆+后台记忆管家**

基于 Next.js 16 + SQLite 的自托管角色陪伴应用。用户创建角色卡并接入任意兼容 OpenAI Chat Completions 格式的模型接口后开始聊天；聊天后台自动提取长期记忆，按相关性注入上下文，支持 full/local/vector/hybrid 四种注入模式。内置 Agent 可读取角色、对话与记忆并生成待批准的修改提案，逐项审批后写入且可撤销。数据以单个 SQLite 文件加三个媒体目录保存于本机，支持源码运行或 Docker 部署。许可为 PolyForm Noncommercial 1.0.0，禁止商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聊天中自动提取长期记忆，支持新增/合并/取代判定与分层预算注入
- 内置 Agent 生成可逐项批准的记忆与角色卡修改提案，支持撤销与修订历史
- 兼容 OpenAI Chat Completions 格式的多接口配置与模型切换
- AI 生图支持 Stable Diffusion WebUI、NovelAI、ComfyUI 及自定义接口

## 适用场景

- 自托管一个带长期记忆的 AI 角色陪伴应用
- 导入 SillyTavern 角色卡与预设并管理长期记忆库
- 让内置 Agent 排查聊天问题、整理矛盾记忆

## 场景标签

`聊天机器人` `Agent 记忆` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L7: 一个自托管的 AI 角色陪伴应用：角色会记住你们之间的事，
> L28: LumiMuse 适合想和一个角色**长期相处**的人。你写下角色的性格和开场白，接上任意一个兼容 OpenAI 格式的模型，就可以开始聊天。聊得久了，角色会记得你说过的话、你们的约定和一起经历的事。
> L84: 需要 Node.js **24 或更新**，以及一个兼容 OpenAI Chat Completions 格式的模型接口。

## 星数曲线

```mermaid
xychart-beta
    title "in30mn1a/LumiMuse 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-16", "2026-12-28", "2027-01-02"]
    y-axis "stars" 28 --> 33
    line [29, 30, 31, 32, 32]
```

2026-12-04 29 → 2027-01-02 32（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `7eb8783e3419` · [字段定义](../../DATASET.md)*
