# jimmytherat33/agent-huang

⭐ 18 · JavaScript · 推送 2026-12-20 · [GitHub](https://github.com/jimmytherat33/agent-huang) · 个人维护

**Chrome 侧边栏 AI agent，用浏览器工具自动执行网页任务**

以 Chrome Manifest V3 扩展形式安装的浏览器 agent：在侧边栏控制台用自然语言下达任务，agent 分步规划并调用浏览器工具（打开、读取、点击、填表、滚动、运行 JavaScript、截图、下载、修改 DOM）。默认通过 build.nvidia.com 的免费 API key 接入，也可在设置中改 Base URL 与 Model 指向任何 OpenAI 兼容端点。支持技能库保存可复用流程、schedule_event 定时后台运行、不可逆操作后的确认校验与长会话消息压缩。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 侧边栏控制台驱动浏览器工具集（open/read/click/fill/run_js/screenshot/download 等）
- OpenAI 兼容 API 接口，可自定义 Base URL 与 Model 指向其他提供商
- Skills 库保存带精确选择器的可复用操作流程，可按会话启用
- schedule_event 定时后台运行，含不可逆操作确认与消息压缩机制

## 适用场景

- 让 agent 代为完成网页多步操作（发帖、填表、通过小部件）
- 定时后台检查收件箱或执行周期性任务
- 用技能库固化某网站的固定操作流程后一键重放

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: Agent Huang brings AI intelligence into the Chrome browser — a powerful AI agent that lives in your sidebar and can 
> L18: You're not locked to NVIDIA. Agent Huang speaks the OpenAI-compatible API, so you can point it at Claude, OpenAI, G

## 星数曲线

```mermaid
xychart-beta
    title "jimmytherat33/agent-huang 星数(近 5 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 13 --> 19
    line [14, 15, 16, 18, 18]
```

2026-12-10 14 → 2026-12-21 18（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `cdeab5732909` · [字段定义](../../DATASET.md)*
