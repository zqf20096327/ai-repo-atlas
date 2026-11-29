# ZicongCheung/CodeNexus

⭐ 3 · Go · MIT · 推送 2026-10-24 · [GitHub](https://github.com/ZicongCheung/CodeNexus) · 个人维护 · 中文 README

**把 WorkBuddy/CodeBuddy 与 Trae CN 账号池聚合成 OpenAI 兼容 API 的本机网关**

Go 编写的单二进制本地网关：将个人 WorkBuddy/CodeBuddy 与 Trae CN 账号凭证集中入池，对外提供 OpenAI Chat、OpenAI Responses、Anthropic Messages 三类协议接口，供编辑器、脚本、Agent 统一调用。核心机制包括健康分加权的混池调度、首字节前故障转移、429 退避与熔断、模型名扁平化跨源择优，以及签到/保活等六类定时任务。附 Svelte 控制台（go:embed）管理账号、用量与配置；提供 6 平台产物与多架构 Docker 镜像。README 声明仅限本人账号本地自用，存在违反上游服务条款与封号风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三种协议入口：OpenAI Chat、OpenAI Responses、Anthropic Messages，流式与非流式
- 健康分加权混池调度：故障转移、429 退避、熔断、401 换票、会话粘性
- 六类定时任务（签到/出行/活跃/保活/黑猫/成长），签到含 9074 风控退避
- Svelte 控制台内嵌二进制，95 项配置可视化，84 项热生效

## 适用场景

- 让编辑器和本地 Agent 用一个 base_url 调用多个编码账号的额度
- 统一查看各账号的令牌/积分用量与到期分布
- 自动完成账号签到与保活任务

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: > **本机 AI 编码账号网关** — 把 WorkBuddy / CodeBuddy 与 Trae CN 的账号，汇聚成一个 OpenAI 兼容 API。
> L28: `CodeNexus` 是一个 **Go 单二进制**：一个进程、一个端口、一个控制台、一个 `base_url`，同时承载两类上游账号与三类对外协议。
> L92: 1. **入口统一、出口适配**：对外只暴露统一协议；对内由 `upstream.Upstream` 接口屏蔽差异（鉴权、请求、流式解析、错误分类）。


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `acc16c139383` · [字段定义](../../DATASET.md)*
