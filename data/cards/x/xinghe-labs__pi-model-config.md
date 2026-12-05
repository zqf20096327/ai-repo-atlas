# xinghe-labs/pi-model-config

⭐ 3 · JavaScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/xinghe-labs/pi-model-config) · [官网](https://www.npmjs.com/package/pi-model-config) · 组织维护 · 中文 README

**给 Pi 用户添加并同步第三方模型端点配置的 CLI 扩展**

Pi 编码代理的扩展包：从 URL 与 API key 添加第三方、自托管或代理网关端点，从端点元数据、models.dev 与模型名三类来源推导 contextWindow、maxTokens、reasoning 等字段并写入 models.json。提供 add/edit/sync/check/models/default 子命令，写入前打印计划并备份，同步时端点不可达则跳过删除，运行时由其他扩展管理的 provider 不会被改写。安装后需重启会话或 /reload 生效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从端点 /models 元数据、models.dev 与模型名推导配置字段并标注来源
- add/sync 写入前打印计划，--all/--only 显式同意，每次写入先备份
- sync 移除前需探测成功，端点宕机不会清空配置
- 中文交互界面，支持 RPC/JSON/print 非交互模式

## 适用场景

- 给自托管或代理的 OpenAI 兼容网关生成 Pi 配置
- 端点模型列表变化后同步本地 models.json
- 会话启动时静默审计配置漂移并用 --fix 修复

## 场景标签

 · 领域:LLM 基础设施/模型配置管理

## 证据(README 行号)

> L11: A Pi extension for adding a third-party, self-hosted or proxied model endpoint to
> L90: Nothing validates any of it. `/model-config add` asks for the URL, the API type,

## 星数曲线

```mermaid
xychart-beta
    title "xinghe-labs/pi-model-config 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-05"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-05 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `30ae0c071258` · [字段定义](../../DATASET.md)*
