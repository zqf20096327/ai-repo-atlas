# BangDills/saaschet

⭐ 17 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/BangDills/saaschet) · [官网](https://celiuz.id) · 个人维护

**自托管 AI coding agent 平台：连 GitHub 仓库即可对话改代码**

基于 Next.js + Vercel AI SDK 构建的开源自托管编码 Agent 平台：接入 GitHub 仓库后可读/写/搜索代码、建分支与 PR，提供多模型对话、tool-calling、实时流式输出与后台 Agent 运行（关标签可恢复）。通过 Daytona 沙箱执行代码，含积分计费、Supabase 认证、仪表盘与 issue/PR 维护工作流。部署推荐 Coolify（Docker），Vercel 与 cPanel 为 legacy 途径。项目自述处于早期阶段，接口可能随提交变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- GitHub App 集成：读写/搜索代码、建分支与 PR，操作以 bot 身份出现
- 后台 Agent 运行与恢复：关闭标签后任务继续，UI 重连 live stream
- Daytona 临时沙箱执行代码（4 vCPU/8GB RAM 配置）
- 6 个 OpenAI 兼容模型均支持 function-calling

## 适用场景

- 让 AI Agent 直接在连线的 GitHub 仓库里读代码、改代码、发 PR
- 维护开源项目时做 issue 分诊、PR 审阅队列与发布准备
- 在对话中查最新库文档与联网搜索

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L6: Platform AI coding agent dengan integrasi GitHub, live sandbox execution, multi-model OpenAI-compatible, dan dashboa
> L16: ### AI Chat & Agent Mode

## 星数曲线

```mermaid
xychart-beta
    title "BangDills/saaschet 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-26", "2026-12-31"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-24 16 → 2026-12-31 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `290cc544e584` · [字段定义](../../DATASET.md)*
