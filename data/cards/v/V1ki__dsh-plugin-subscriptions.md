# V1ki/dsh-plugin-subscriptions

⭐ 689 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/V1ki/dsh-plugin-subscriptions) · 个人维护 · 中文 README

**将八大订阅账号接入 DeepSeek Harness 作为 LLM 提供方的插件**

DeepSeek Harness 的插件，通过 OAuth 登录（浏览器 OAuth、设备码流程、Claude Code 凭据导入、平台 API key 等方式）把 ChatGPT、Claude、Grok、Copilot、Google AI Ultra、Kimi、GLM、Qwen 订阅转换为 DSH 会话中的 LLM 提供方，无需 API key。提供多账号池与配额感知故障转移、每提供商内置工具（web_search/x_search/图像与视频生成）、用量仪表盘（26 周热力图、配额周期图表）与每模型可见性/推理力度等细粒度配置。凭据与用量数据本地存储于 ~/.dsh 目录，权限 0600。要求 DSH >=0.2.0-rc.2。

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

- 八条订阅路由，浏览器 OAuth 登录即接入，无需 API key
- 多账号池、配额感知故障转移与 429 等待重试
- 内置订阅工具：Codex web_search、Grok x_search、GPT/Grok 图像生成与视频生成
- Usage 仪表盘：26 周热力图、token 趋势、配额周期图表

## 适用场景

- 已有 ChatGPT/Claude/Grok 订阅，想在 DSH 会话中直接调用这些模型
- 多账号管理订阅额度并自动在配额用尽时切换
- 在对话中内联生成与编辑图像、生成短视频
- 按提供商/账号/时间范围查看 token 用量与配额周期

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Use your **ChatGPT (Codex)**, **Claude**, **Grok (X Premium)**, **GitHub Copilot**, **Google AI Ultra**, **Kimi Code
> L102: > **DSH compatibility:** Requires DSH `>=0.2.0-rc.2`. Plugin `0.11.1` was tested with DSH `0.4.0-rc.1`. See Develo
> L107: dsh plugin --profile web add dsh-plugin-subscriptions

## 星数曲线

```mermaid
xychart-beta
    title "V1ki/dsh-plugin-subscriptions 星数(近 22 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 642 --> 693
    line [646, 656, 658, 659, 661, 665, 669, 672, 673, 676, 678, 681, 682, 683, 684, 685, 686, 685, 686, 685, 688, 689]
```

2026-12-02 646 → 2026-12-31 689（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e38b574e01a2` · [字段定义](../../DATASET.md)*
