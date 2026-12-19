# jtmckay/existential

⭐ 10 · Shell · AGPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/jtmckay/existential) · [官网](https://existential.company) · 个人维护

**自托管便携工作区：笔记与自动化持久运行，附离线 AI 助手**

把一组开源应用编排为一个自托管系统：workspace/ 文件夹承载 markdown 笔记、.decree/ 自动化与 .capture/ 捕获内容；Decree 守护进程按计划、收件或 API 触发自动化；code-server 提供浏览器端编辑器与 claude/opencode 终端，可让 agent 把口述流程写成自动化文件；ntfy 推送通知，qmd 提供全目录检索。Core 无 GPU 可用（CPU 小模型），可选托管模型或 GPU 模型服务器；部署依赖 Docker 与 git clone 脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动化以纯文件形式保存（cron/machine/script），可读可迁移
- 每天生成 you-were-here 摘要并经 ntfy 推送到手机
- 所有模型调用走统一的 OpenAI 兼容 /v1 URL（ollama/llama.cpp 等均可提供）
- 服务即文件夹，开关以单行命令启用，禁用服务不落盘

## 适用场景

- 把笔记中记录的流程一次性捕获为定时自动化
- 在自有硬件上运行离线可用的个人 AI 助手与知识库
- 用语音与照片生成可检索的文本记录
- 用同一台机器顺带跑 Nextcloud、Immich、记账等生活应用

## 场景标签

`AI 助手` `知识库管理` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Can't remember what you've forgotten? Change your environment to remember for you. Existential is that environment: 
> L27: Underneath it is a curated set of open-source apps run as one system on your own hardware, with
> L86: `look_back` plugin turns those days into what you did this week, month or year. Anything that needs a model reaches

## 星数曲线

```mermaid
xychart-beta
    title "jtmckay/existential 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-19"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-16 10 → 2026-12-19 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `567db678cc4d` · [字段定义](../../DATASET.md)*
