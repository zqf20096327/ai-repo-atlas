# shuanglongdujian/dsh-doubao-signin

⭐ 18 · JavaScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/shuanglongdujian/dsh-doubao-signin) · [官网](https://github.com/shuanglongdujian/dsh-doubao-signin) · 个人维护 · 中文 README

**把豆包网页账号封装为 DSH 插件与本地 API 网关的工具**

面向 DeepSeek Harness（DSH）宿主的插件，将豆包网页端的对话、识图、生图、生视频与签到功能封装为本地能力：doubao-smart 按意图与额度水位自动选择推理档位，豆包之眼提供 8 种视觉理解模式，另提供 OpenAI/Anthropic/MCP 兼容网关与 /ui 控制台，可脱离 DSH 独立运行。凭据仅存本机，提供体检 Doctor、脱敏日志与消费开关。上游基于私有网页协议，README 明确无 SLA，仅限个人学习研究。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- doubao-smart 按 0x/0.01x/0.46x 档位与额度自动路由
- 豆包之眼 8 模式视觉理解，带 24h SHA-256 本地缓存
- Seedream/Seedance 无水印生图生视频与多引擎对比
- OpenAI/Anthropic/MCP 网关 + 多账号池签到管理

## 适用场景

- 在 Cursor/Claude Code 等客户端接入本机豆包网关
- 让纯文本模型通过豆包之眼读取截图与表格
- 多账号自动签到与额度到期提醒
- 文生图/文生视频并直接在聊天窗播放

## 场景标签

`模型网关` `图像生成` `视频生成` · 领域:Agent 开发

## 证据(README 行号)

> L16: 将 **豆包（15 对话/工作模型 · `doubao-smart` 智能省流 · 豆包之眼 8 模式免费识图 · Seedream 无水印生图与 8 套风格预设 · Seedance 无水印生视频 · 隐身每日/全号批量签到与里
> L114: |**OpenAI / Anthropic / Vision / MCP 网关**|在设置页开启 `openaiGatewayEnabled` 或独立跑 `npm run gateway` / `npm run mcp`；支持 
> L121: - **Cherry Studio / Cursor / Cline / Toonflow（OpenAI 协议）**：Base URL `http://127.0.0.1:8793/v1`，Key 填任意非空值（如 `local

## 星数曲线

```mermaid
xychart-beta
    title "shuanglongdujian/dsh-doubao-signin 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 6 --> 19
    line [7, 12, 13, 14, 15, 16, 17, 18, 18]
```

2026-12-10 7 → 2026-12-21 18（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `722f34bc144b` · [字段定义](../../DATASET.md)*
