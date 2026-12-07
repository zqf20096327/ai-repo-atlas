# RobbsLuo/Coding2API

⭐ 57 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/RobbsLuo/Coding2API) · [官网](https://github.com/RobbsLuo/Coding2API/pkgs/container/coding2api) · 个人维护 · 中文 README

**为个人/团队把 12 个编程渠道凭证池封装成 OpenAI 兼容 API**

FastAPI 网关服务，将 CodeBuddy 国内/国际、TRAE SOLO、OpenCode Zen、Kilo、Qoder、CodeArts、OfficeAce、小浣熊、灵犀、GitHub Copilot、Qwen Code 等渠道的账号凭证统一入池，对外暴露 OpenAI/Responses/Anthropic/Gemini 兼容端点；提供健康度调度与会话粘性、三角色权限、审计日志、用量统计与月度账单、Prometheus 指标。凭证通过设备码/OAuth/粘贴会话方式导入；支持源码运行与 Docker 部署（amd64/arm64 镜像）。README 声明为逆向接口，仅供学习研究，未做安全审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多协议出口：OpenAI、Responses、Anthropic、Gemini SDK、embeddings 端点
- 公共凭证池：健康度调度、额度探测、签到、会话粘性
- 三角色（admin/operator/viewer）用户管理与审计日志、脱敏统计
- 提供 Docker 镜像（linux/amd64 与 linux/arm64）与管理台 Web 界面（中/英文）

## 适用场景

- 把多个编程助手的订阅凭证汇聚成统一 API 供客户端调用
- 团队内按人统计各渠道模型的用量与成本
- 自托管管理凭证池并以角色权限分发给成员使用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: 把 12 个内置渠道（CodeBuddy 国内 / 国际、TRAE SOLO、OpenCode Zen、Kilo、Qoder、CodeArts、OfficeAce、小浣熊、灵犀、GitHub Copilot、Qwen Code）与可
> L15: - **多协议出口**：`/v1/chat/completions`（流式 / 非流式）、`/v1/completions`、`/v1/responses`（Codex CLI）、`/v1/messages`（Claude Cod
> L16: - **统一调度**：扁平名按健康度选号，`模型@渠道` 强制。顺序：免费渠道 → 在途最少 → 到期额度（36h 主窗口，打平比 7 天）→ 健康度 / 分级冷却 → 同分按 id。凭证**权重**（`-1000..1000`）

## 星数曲线

```mermaid
xychart-beta
    title "RobbsLuo/Coding2API 星数(近 20 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 20 --> 60
    line [23, 37, 39, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 50, 51, 54, 55, 56, 57]
```

2026-11-07 23 → 2026-12-07 57（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `ea0907037d51` · [字段定义](../../DATASET.md)*
