# wycto/dsh-dock

⭐ 16 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/wycto/dsh-dock) · [官网](https://www.npmjs.com/package/dsh-dock) · 个人维护 · 中文 README

**DeepSeek Harness（dsh）的功能坞插件：统一管理用量、模型与任务体验**

以 dsh 插件形式提供的面板，将模型余额、LLM 用量记账、模型 Provider 管理、MCP 服务器管理、任务动画与通知（钉钉/飞书群推送）、语音朗读、图片理解代理、Git 管理增强、远程访问和十款小游戏等模块集中注册与开关。每个功能为独立模块，带注册表、开关与错误隔离。用量记账支持自定义模型单价、多段分时价与节假日谷价。要求 dsh 环境与 Node.js 18+，经 `dsh plugin` 安装进 web profile。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 用量记账：可配置各模型单价、分时价与节假日谷价，支持 CSV 导出与图表统计
- 任务通知按事件×渠道勾选，支持钉钉/飞书群机器人推送与语音播报
- MCP 服务器管理写回 profile 后热生效，支持 stdio 与 Streamable HTTP
- 每个功能独立模块，可开关、错误隔离、即插即用

## 适用场景

- 统计和核算 DeepSeek Harness 的 LLM 调用 Token 与费用
- 一屏查看各 Provider 的模型余额与配额
- 任务完成或异常时通过钉钉/飞书接收群推送
- 通过账号密码从手机或局域网设备远程访问同一 dsh 实例

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L6: **DeepSeek Harness 功能坞插件**：用一张管理面板，统一注册、开关所有小功能。
> L95: |**模型管理**|管理自定义模型 Provider 本身：新增 / 编辑 / 删除（OpenAI 兼容、Anthropic Messages 等）、API Key 写入本机凭据库、拉取上游 `{baseURL}/models` 
> L97: |**MCP管理**|管理 DSH 使用的 MCP 服务器：列表 / 新增 / 编辑 / 删除 / 启停，显示实时状态（active/inactive/failed/disabled）与已注册工具名；写回当前 profile 的 
> L170: 要求：DeepSeek Harness 环境（dsh），Node.js 18+。

## 星数曲线

```mermaid
xychart-beta
    title "wycto/dsh-dock 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-02 16 → 2026-12-31 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d5f70033ee60` · [字段定义](../../DATASET.md)*
