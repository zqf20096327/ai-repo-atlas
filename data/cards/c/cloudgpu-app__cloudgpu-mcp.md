# cloudgpu-app/cloudgpu-mcp

⭐ 3 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/cloudgpu-app/cloudgpu-mcp) · [官网](https://cloudgpu.app/docs/mcp) · 组织维护

**给 AI agent 提供 GPU 租用与比价的 MCP 服务器和 CLI**

CloudGPU 以本地 stdio 与远程 Streamable HTTP 两种方式提供 MCP 服务器，供 Cursor、Claude Code、Codex 等 MCP 客户端调用。工具集覆盖区域 GPU 报价查询、成本对比、按预算租用实例、后台运行命令、日志查看、SFTP 文件上传下载与实例销毁；计费支持按分钟或按整小时两种模式，并要求先出报价、经用户批准后再租用。同一 API key 还可用于其 OpenAI 兼容的托管模型 API，不租 GPU 也能推理。连接账号走浏览器审批流程，可设置消费上限与并发数。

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

- list_regional_offers / estimate_cost 提供实时 GPU 报价与免费估算
- create_instance / run_job 支持预算上限、闲置上限与幂等重试
- 提供 SFTP 上传下载、tail_logs、自动关停等全流程实例管理
- 附带两个 Agent Skill 及 Claude/Codex 插件市场安装方式

## 适用场景

- 让 agent 先报价再按预算租 GPU 跑 LoRA 微调并取回产物
- 在 ComfyUI/JupyterLab 等模板上按计费周期比价后开实例
- 通过 OpenAI 兼容 API 直接调用托管模型推理
- 只读模式下匿名查询各区域 GPU 库存与价格做规划

## 场景标签

 · 领域:AI 基础设施/算力接入

## 证据(README 行号)

> L5: CloudGPU is a GPU rental MCP server and CLI. In a local MCP client, use `list_regional_offers` to compare GPUs and `
> L11: It is a local (stdio) MCP server. It works with any MCP client that can start one: Codex, Claude Code, Cursor, Clin

## 星数曲线

```mermaid
xychart-beta
    title "cloudgpu-app/cloudgpu-mcp 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `eba24776c97c` · [字段定义](../../DATASET.md)*
